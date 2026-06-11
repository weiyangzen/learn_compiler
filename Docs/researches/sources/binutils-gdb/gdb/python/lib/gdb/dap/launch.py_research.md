# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/launch.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/launch.py`
- Purpose: implements DAP `launch`, `attach`, and `configurationDone`, with launch/attach deferred until configuration is complete.
- Important symbols/config: `_LaunchOrAttachDeferredRequest` stores the pending action globally in `_launch_or_attach_promise`; `escape_filename` quotes for CLI `file`/`core-file`; `launch()` sets cwd/program/args/env and later runs `start`, `starti`, or `run`; `attach()` supports `pid`, `target remote`, or `coreFile`.
- Dependencies/integration/risks: coordinates with `.events.expect_process/expect_stop/exec_and_expect_stop`, `.server.DeferredRequest`, and `.startup`; only one launch/attach can be pending, quoting is command-string based rather than argument-vector based, and the split between setup and actual run is chosen to keep responses timely rather than strictly ordered with events.
