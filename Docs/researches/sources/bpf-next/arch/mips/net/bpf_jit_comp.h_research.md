# Research: sources/bpf-next/arch/mips/net/bpf_jit_comp.h

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/net/bpf_jit_comp.h`
- Purpose: shared definitions for the MIPS eBPF JIT.
- Important symbols/config: declares MIPS register numbers, `MIPS_JMP_MASK`, `JIT_MAX_ITERATIONS`, pseudo-ops `JIT_JNSET/JIT_JNOP`, descriptor flag `JIT_DESC_CONVERT`, and `struct jit_context`. Provides the `emit()` macro over `uasm_i_*`, LL/SC workaround macros, register access/clobber tracking, and function prototypes for shared and per-width JIT stages.
- Dependencies/integration: central contract between `bpf_jit_comp.c` and the 32/64-bit backend implementations.
- Risks/study notes: this header encodes calling/stack assumptions and workaround policy; any backend mismatch against these conventions will miscompile programs.
