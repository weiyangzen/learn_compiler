# Research: sources/bcc/tools/tplist.py

Source group: `group-000083-feb68c6be9ae`
Grouped report: `Docs/researches/groups/group-000083-feb68c6be9ae_research.md`

## `sources/bcc/tools/tplist.py`
Purpose: enumerate kernel tracepoints or USDT probes and optionally print field/argument detail. Important symbols/configuration: `trace_root`/`event_root`, `print_tpoint_format`, `print_tracepoints`, `print_usdt`, `print_usdt_details`, `-p/--pid`, `-l/--lib`, and verbosity levels controlling whether formats, locations, and arguments are printed. Dependencies/integration: filesystem reads under `/sys/kernel/debug/tracing/events` for tracepoints and BCC `USDT` for user probes; filtering is shell-style via `fnmatch`, not regex. Risks/study notes: broad `except` suppresses specific failure modes, probe deduplication is by `short_name()` only, and output fidelity depends on runtime tracefs/debugfs presence plus USDT metadata availability.
