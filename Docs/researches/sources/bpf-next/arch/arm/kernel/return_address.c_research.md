# Research: sources/bpf-next/arch/arm/kernel/return_address.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/return_address.c`
- Purpose: implements `return_address(level)` for ARM by walking stack frames.
- Important symbols/config: `struct return_address_data`, callback `save_return_addr()`, exported `return_address()`.
- Dependencies: current stack frame builtins, arch stack unwinder, optional kretprobe-aware stackframe fields.
- Integration role: helper for tracing/debug paths that need caller return PCs without full stack dumps.
- Risks: depends on unwindability of the current stack; adds `+2` internal frame skip, so semantics are tied to current implementation layers.
- Study notes: starts from the current frame and explicitly seeds `frame.pc` with a local label rather than the builtin return PC.
