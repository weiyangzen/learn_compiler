# Research: sources/bcc/examples/tracing/vfsreadlat.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/vfsreadlat.py`
Purpose: user-space driver for `vfsreadlat.c` that periodically prints and clears the latency histogram. It accepts optional `interval` and `count` positional arguments.

Important symbols/configuration: loads `src_file="vfsreadlat.c"`, attaches both `kprobe` and `kretprobe` to `vfs_read`, and uses `b["dist"].print_log2_hist("usecs")`. KeyboardInterrupt sets `do_exit` so a partial histogram is still printed once.

Dependencies/integration/risk/study notes: integration is intentionally split across `.py` and `.c`, unlike most embedded-text examples in this directory. The argument parsing is minimal and uses a broad `except`, which is acceptable for a sample but not robust CLI handling.
