# Research: sources/bpf-next/arch/riscv/net/bpf_jit_core.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/riscv/net/bpf_jit_core.c`
- Purpose: common JIT orchestration for RISC-V BPF programs: iterative sizing, image allocation, final emission, finalization, text copy/invalidate, and JIT memory cleanup.
- Important symbols/config: `NR_JIT_ITERATIONS` bounds convergence attempts; `build_body()` iterates `bpf_jit_emit_insn()` and records offsets; `bpf_int_jit_compile()` performs sizing passes, allocates packed RW/RX images plus extable space, finalizes, and publishes `prog->bpf_func`.
- Dependencies: backend-specific `bpf_jit_build_prologue/epilogue()` and `bpf_jit_emit_insn()`, BPF arena VM helpers, CFI offsetting, packed JIT image alloc/finalize APIs, and text patching mutexes.
- Integration/risk/study notes: convergence depends on compressed-vs-uncompressed branch shrinking and call encoding choices; error paths distinguish between main-program and subprog extra-pass flows; packed-image finalize semantics are important because some frees occur on partially finalized images.
