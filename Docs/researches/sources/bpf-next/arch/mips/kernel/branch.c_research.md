# Research: sources/bpf-next/arch/mips/kernel/branch.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/branch.c`
- Purpose: branch-delay-slot/exception EPC computation and branch emulation across classic MIPS, microMIPS, MIPS16e, R6 compact branches, DSP/FPU/Octeon variants.
- Important symbols: `__isa_exception_epc`, `__mm_isBranchInstr`, `__microMIPS_compute_return_epc`, `__MIPS16e_compute_return_epc`, `__compute_return_epc_for_insn`, `__compute_return_epc`, `__insn_is_compact_branch`.
- Dependencies/integration: depends on instruction format headers, pt_regs, FPU ownership/state, DSP control, current task state, and userspace instruction fetch via `__get_user`.
- Risks/study notes: this is correctness-critical exception logic; the file mixes ISA emulation, ABI mode bits, branch-likely semantics, and signal forcing on fault, so architecture corner cases dominate.
