# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/events.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/events.py`
- Purpose: central DAP event bridge for process/thread/module/continued/stopped/exited behavior plus stop-reason normalization.
- Important symbols/config: `inferior_running` is the global “running” bit used by request gating; `expect_process`, `expect_stop`, and `exec_and_expect_stop` coordinate command-driven event sequencing; `stop_reason_map` maps GDB stop reasons to DAP reasons.
- Dependencies/integration/risks: subscribes broadly to `gdb.events.*`, emits via `.server.send_event`, and coordinates with `.modules`, `.scopes`, `.startup`; several globals are intentionally racy across threads, `_on_stop` assumes `event.details["reason"]` is mappable when present, and infcall/corefile special cases exist to avoid duplicate or malformed stop events.
