# Research: sources/bpf-next/arch/sparc/net/bpf_jit_32.h

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/net/bpf_jit_32.h`
Purpose: register convention contract between the 32-bit JIT compiler and helper assembly stubs. Important symbols: numeric register IDs (`G*`, `O*`, etc.), semantic aliases (`r_A`, `r_X`, `r_SKB_DATA`, `r_saved_O7`, etc.), and extern declarations for helper entry points in `bpf_jit_asm_32.S`. Dependencies/integration: included by both the compiler and assembly file; register roles are assumed throughout generated code. Risks/study notes: this header effectively defines the 32-bit JIT ABI; mismatches with emitted call/return sequences would corrupt execution.
