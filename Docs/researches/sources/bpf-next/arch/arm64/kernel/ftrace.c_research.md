# Research: sources/bpf-next/arch/arm64/kernel/ftrace.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/ftrace.c`
Purpose: architecture-specific dynamic ftrace patching, symbol/address adjustment, module PLT handling, and function-graph integration for arm64. Important symbols are `ftrace_call_adjust()`, `arch_ftrace_get_symaddr()`, `ftrace_modify_code()`, `ftrace_make_call()/ftrace_make_nop()`, CALL_OPS literal handling via `ftrace_rec_set_ops()`, and graph hooks like `prepare_ftrace_return()`. Dependencies include AArch64 instruction encoders/decoders, text patching helpers, BTI layout assumptions, module PLT support, and core ftrace data structures such as `dyn_ftrace` and `ftrace_ops`. Integration role: it bridges compiler-emitted tracing sites to runtime patching and tracing dispatch, including module reachability constraints. Risks center on exact instruction layout assumptions, BL range/PLT fallback correctness, and patch-site validation when BTI or patchable-function-entry modes differ. Study notes: track the three site formats separately: old `mcount`, patchable entry without pre-NOPs, and patchable entry with CALL_OPS.
