# Research: sources/bcc/tools/stacksnoop.lua

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/stacksnoop.lua`
- Purpose: Lua/BCC equivalent of a “print a kernel stack on every hit” tool for one kernel function.
- Important symbols: BPF `stack_traces` and `events`, `trace_stack()` capturing `stack_id`, pid, and comm; Lua side resolves frames with `BPF.SymbolCache`.
- Dependencies/config: `bcc-lua`, `ffi`, argparse helper in `utils`, kprobe attachment to the requested function.
- Integration role: demonstrates the Lua bindings for perf buffers and stack-trace walking.
- Risks/study notes: the embedded C line `data.stack_id = stack_traces.get_stackid(ctx, 0),` appears to have a trailing comma instead of a semicolon, which looks like a compile-time bug; PID filter returns bare `return;` in C, unlike the rest of the codebase’s `return 0`.
