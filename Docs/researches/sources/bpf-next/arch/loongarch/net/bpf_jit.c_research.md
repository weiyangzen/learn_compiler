# Research: sources/bpf-next/arch/loongarch/net/bpf_jit.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/net/bpf_jit.c`
- Purpose: full LoongArch eBPF JIT backend, including instruction selection, stack frame/prologue/epilogue generation, tail calls, atomics, exception-table generation for probe-memory accesses, trampoline generation, and text patching.
- Important symbols: `regmap[]`, `build_prologue()/build_epilogue()`, `build_insn()`, `emit_bpf_tail_call()`, `emit_atomic_rmw()/emit_atomic_ld_st()`, `add_exception_handler()`, trampoline helpers, `bpf_int_jit_compile()`, and `bpf_jit_free()`.
- Dependencies/integration: relies on helpers/macros from `bpf_jit.h`, generic BPF core (`bpf_jit_get_func_addr`, trampolines, binary pack allocation), LoongArch instruction encoders, text patching (`larch_insn_text_copy`), and arch exception handling via `EX_TYPE_BPF`.
- Risks: JIT correctness depends on exact BPF-to-LoongArch semantic mapping, especially 32-bit zero/sign extension, tail-call counter preservation across subprog calls, exception-table offsets, and trampoline stack layouts. Far branching is intentionally not implemented beyond certain forms, so oversized programs can fail with `-E2BIG`.
- Study notes: the file mixes three domains: normal BPF JIT, text poke/patching, and BPF trampolines. Read them separately. Probe-memory load/store handling is tightly coupled to `mm/extable.c`.
