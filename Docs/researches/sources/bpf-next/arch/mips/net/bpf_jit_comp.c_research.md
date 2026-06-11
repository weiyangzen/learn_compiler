# Research: sources/bpf-next/arch/mips/net/bpf_jit_comp.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/net/bpf_jit_comp.c`
- Purpose: shared top-level eBPF JIT logic and common emit helpers for MIPS 32/64 backends.
- Important symbols/config: `struct jit_context` consumers use descriptor tables with `JIT_DESC_CONVERT`; helpers include stack save/restore (`push_regs/pop_regs`), branch target/offset calculation, move/ALU/JMP emitters, atomic LL/SC emitters, byte-swap helpers, branch-range conversion (`setup_jmp*`, `finish_jmp`), and `bpf_int_jit_compile()`. Config-dependent behavior includes Loongson/R10000 LL/SC workarounds and `CONFIG_CPU_DADDI_WORKAROUNDS`.
- Dependencies/integration: depends on width-specific `build_prologue/build_epilogue/build_insn`, the micro-assembler API, BPF core allocation/locking helpers, and CPU feature flags.
- Risks/study notes: multi-pass branch relaxation is the core algorithmic feature. Correctness hinges on descriptor convergence and on mapping eBPF zero-extension semantics onto MIPS behavior.
