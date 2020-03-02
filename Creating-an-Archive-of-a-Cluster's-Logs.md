Starting with ParallelCluster 2.6.0, [CloudWatch logs integration](https://docs.aws.amazon.com/parallelcluster/latest/ug/cloudwatch-logs.html) is enabled by default. This means a cluster's system, scheduler, and node daemon logs are stored in a CloudWatch log group. These logs prove particularly useful when debugging issues with ephemeral compute nodes, like unexpected scaling behavior and node initialization failures.

CloudWatch Logs Insights provides one method for interacting with your cluster's log data. The [user guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html) contains information that will enable you to query and analyze your cluster's log data from the CloudWatch console.

However, sometimes it's easier to work with the log files on your local machine. You can use the [utility script in this repo](https://github.com/aws/aws-parallelcluster/blob/develop/util/logging/retrieve-cluster-logs.py) to easily extract an archive of a cluster's logs from CloudWatch. Here's an example:

```bash
#!/bin/bash
BUCKET=logs-export-bucket
CLUSTER_NAME=cluster-with-logs
CLUSTER_REGION=us-west-1
wget https://raw.githubusercontent.com/aws/aws-parallelcluster/develop/util/logging/retrieve-cluster-logs.py
python retrieve-cluster-logs.py --cluster ${CLUSTER_NAME} --region ${CLUSTER_REGION} --bucket ${BUCKET}
```

That script will write a tarball containing a file for each of a cluster's log streams to the working directory. It does this by first exporting to the specified S3 bucket an archive of all log streams containing data. It then downloads and decompresses these individual archives and compresses them into a single archive.

![cloudwatch-logs-archive](https://user-images.githubusercontent.com/55806862/75693747-44d86380-5c5c-11ea-90fa-ea843136be86.png)

There are a few things to keep in mind when using this script:
* It depends on the `boto3` python module.
* The bucket supplied to the script must [reside in the same region as the cluster's log group](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/S3ExportTasks.html#CreateS3Bucket), and the bucket's owner must [enable the access CloudWatch requires](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/S3ExportTasks.html#S3Permissions).
* Depending on a cluster's age and size, the quantity of log data may be quite large. This is important because the data exported to S3 is not deleted. You can utilize the script's `--from-time` and `--to-time` parameters to reduce the amount of data exported to S3.
* Always ensure that any sensitive information has been removed when attaching logs extracted by this script to github issues.
***
