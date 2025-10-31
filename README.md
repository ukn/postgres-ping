# postgres-ping

Simple postgres ping tool.

Could be useful to track db reachability during maintenance work.

# Configuration

Use the following environment variables can be set to override default connection params:

```
envVar - description (default value)
-----------------------------
user - username (postgres)
pass - password (empty string)
host - db hostname or ip (127.0.0.1)
port - db port (5432)
dbname - database name (postgres)
sslmode - ssl mode (disable)
timeout - connection timeout (2s)
verbose - verbose console logging (false)
interval - ping interval (2s)
```

To read `pass` from stdin:
```
read -s pass
export pass
```


## AWS IAM Authentication

To use AWS IAM role-based authentication instead of password authentication, set the following:

```
envVar - description (default value)
-----------------------------
use_iam - enable IAM authentication (false)
aws_region - AWS region for RDS instance (required when use_iam is true)
user - IAM database user (postgres)
host - RDS endpoint hostname
port - RDS port (5432)
dbname - database name (postgres)
sslmode - ssl mode (recommended: require for IAM)
```

### Prerequisites for IAM Authentication

1. Your RDS instance must have IAM authentication enabled
2. An IAM database user account must be created
3. The IAM role/user running this tool must have the `rds-db:connect` permission for the target database user
4. AWS credentials must be available (via environment variables, IAM role, or AWS credentials file)

### Example Usage with IAM

```bash
export use_iam=true
export aws_region=us-east-1
export user=iamdbuser
export host=mydb.123456789012.us-east-1.rds.amazonaws.com
export port=5432
export dbname=myappdb
export sslmode=require
./postgres-ping
```
