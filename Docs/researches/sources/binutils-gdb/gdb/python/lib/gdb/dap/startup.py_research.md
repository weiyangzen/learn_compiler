# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/startup.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/startup.py`
- Purpose: foundational DAP support module for thread identity, thread spawning, logging, command execution, queue abstraction, and exception normalization.
- Important symbols/config: `DAPQueue` adapts to Python version; `DAPException` is the “expected failure” wrapper; `start_dap` enables pending breakpoints and starts the DAP thread; `in_gdb_thread` / `in_dap_thread` enforce thread affinity; `LoggingParam` and `LogLevelParam` expose `debug dap-log-file` and `debug dap-log-level`.
- Dependencies/integration/risks: imported first by the DAP package to avoid circular initialization; logging and thread wrappers are used nearly everywhere, and `exec_and_log` only wraps `gdb.error`, while other exception types propagate.
