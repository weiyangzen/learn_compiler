# Research: sources/bpftrace/src/util/system.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/system.cpp`
Provides `/proc`/system helpers: resolve pid executable and maps, enumerate pids, execute subprocesses and capture output, collect mapped files for one/all running pids, read available memory, and enumerate thread IDs. Depends on filesystem, process control, and `Result`. Integration role: shared runtime introspection used by symbol caching, path resolution, and likely diagnostics. Risks: several caches are process-lifetime static and never invalidated; subprocess execution captures stdout/stderr together and treats any nonzero exit as `SystemError` without preserving command output in the error.
