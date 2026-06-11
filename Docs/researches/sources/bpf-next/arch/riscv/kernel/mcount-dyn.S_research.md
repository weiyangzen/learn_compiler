# Research: sources/bpf-next/arch/riscv/kernel/mcount-dyn.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/mcount-dyn.S`
- Purpose: dynamic ftrace call trampoline implementation, including full `ftrace_regs` save/restore and optional direct-call fast path.
- Important symbols: `ftrace_caller`, `ftrace_call`, optional `ftrace_caller_direct`, `ftrace_stub_direct_tramp`, stack layout macros.
- Dependencies: dynamic ftrace ABI, `FREGS_*` offsets, optional CALL_OPS and direct-call configs.
- Integration role: actual runtime target of patched ftrace callsites.
- Risks: stack/register layout must stay in sync with `struct ftrace_regs`; CALL_OPS mode depends on literals stored before the callsite and precise `t0` semantics.
- Study notes: in non-CALL_OPS mode the selected tracing function is loaded from `ftrace_call_dest`.
