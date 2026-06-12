# Research: sources/distcc/src/prefork.c

## Purpose
- Implements preforked server process management for distcc daemons.

## Important APIs/Data Structures
- Public-facing function is `dcc_manage_kids`; major internal routines are `dcc_preforking_parent`, `dcc_sigchld_handler`, `dcc_create_kids`, and `dcc_preforked_child`.
- Uses global child-count/state maintained elsewhere, signals, and accepted client socket descriptors.

## Control Flow
- The parent installs a `SIGCHLD` handler, initializes stats, and creates children until the configured limit is reached.
- `dcc_manage_kids` reaps dead children and refills the pool.
- Each child loops accepting requests until it reaches request-count or lifetime limits, serves jobs, updates stats, and exits.
- The signal handler exists mainly to interrupt blocking waits so reaping can occur promptly.

## Dependencies
- Depends on `exec.h`, `netutil.h`, and many unlisted daemon/server/stats helpers.
- Uses `fork`, `accept`, alarms, signals, and syslog-oriented server facilities.

## Integration Points
- This is the process-management layer around the distcc daemon’s request-serving logic.
- Interacts with execution, networking, and statistics subsystems to keep a standing worker pool alive.

## Risks
- Prefork server logic is concurrency-heavy and prone to lifecycle races around signals, accepts, and child exit.
- Lifetime/request caps trade memory hygiene against process churn and must be tuned carefully.

## Test/Build Signals
- Integration-heavy server module that benefits from daemon-level tests.
- The explicit child-management code and stats hooks suggest production hardening against long-lived process issues.
