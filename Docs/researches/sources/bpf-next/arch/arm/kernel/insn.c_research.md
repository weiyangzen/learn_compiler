# Research: sources/bpf-next/arch/arm/kernel/insn.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/insn.c`
- Purpose: generates ARM or Thumb-2 direct branch opcodes at runtime for text patching users.
- Important symbols/config: `__arm_gen_branch_thumb2()`, `__arm_gen_branch_arm()`, exported selector `__arm_gen_branch()`; `CONFIG_THUMB2_KERNEL` chooses encoding.
- Dependencies: opcode composition helpers in `asm/opcodes.h`, WARN infrastructure.
- Integration role: shared branch-encoding primitive for jump labels, patching, and any runtime code rewriting that needs PC-relative branches.
- Risks: strict range checks; wrong `pc` bias handling would misbranch; Thumb-2 range differs from ARM.
- Study notes: Thumb-2 path encodes `S/J1/J2/I1/I2` bits manually, while ARM path uses the classic 24-bit shifted branch immediate.
