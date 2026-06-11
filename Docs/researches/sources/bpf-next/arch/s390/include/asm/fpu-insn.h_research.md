# Research: sources/bpf-next/arch/s390/include/asm/fpu-insn.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/fpu-insn.h`
Purpose/role: C inline wrappers around individual floating-point/vector instructions with sanitizer instrumentation. Important functions include scalar FP helpers (`fpu_ld`, `fpu_std`, `fpu_lfpc_safe`) and a wide set of vector load/store/logic helpers (`fpu_vl`, `fpu_vstm`, `fpu_vperm`, `fpu_vzero`, etc.).

Dependencies/integration: depends on the assembler macro library, exception-table fixups for safe `lfpc`, and instrumentation/KMSAN hooks around memory operands. Risks/study notes: each helper carries a `memory` clobber to keep use inside kernel-FPU critical sections disciplined, and the visible load/store implementations have compiler-feature-dependent addressing variants.
