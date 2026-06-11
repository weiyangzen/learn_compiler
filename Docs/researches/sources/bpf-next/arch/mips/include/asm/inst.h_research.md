# Research: sources/bpf-next/arch/mips/include/asm/inst.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/inst.h`
- Purpose: kernel-side instruction decoding helpers for MIPS and microMIPS.
- Important symbols/config: field extraction macros (`MIPSInst_OPCODE`, `RS`, `RT`, `SIMM`, etc.), `mips_instruction`, `struct mm_decoded_insn`, and `reg16to32[]`.
- Dependencies/integration/risk: depends on UAPI instruction definitions. Integration is emulation, tracing, and exception decoding. Study note: comments mark microMIPS decode structures as internal-only.
