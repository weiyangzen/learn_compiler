# Research: sources/bcc/tests/lua/test_uprobes.lua

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/lua/test_uprobes.lua`
- Purpose: Lua binding tests for uprobe and uretprobe attachment to shared libraries and binaries.
- Important symbols/config: `attach_uprobe{name=..., sym=..., fn_name=..., pid=..., retprobe=...}`, `BPF.num_open_uprobes()`, map `stats`.
- Dependencies: Lua `ffi`, libc `malloc_stats`, `/usr/bin/python3`, `test_helper`.
- Integration role: validates symbol-based attachment, per-PID filtering, and cleanup through `BPF.cleanup()` in teardown.
- Risks/study notes: binary-path and symbol assumptions are host-specific; Python `_start` availability may vary with packaging.
