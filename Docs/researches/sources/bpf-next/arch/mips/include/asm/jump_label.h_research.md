# Research: sources/bpf-next/arch/mips/include/asm/jump_label.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/jump_label.h`
MIPS arch glue for static keys / jump labels. Core pieces are `arch_static_branch()`, `arch_static_branch_jump()`, ISA-dependent instruction mnemonic selection (`B_INSN`, `J_INSN`), `JUMP_LABEL_NOP_SIZE`, and `struct jump_entry`. It depends on `linux/types.h`, `asm/isa-rev.h`, `asm goto`, and external patching support such as `jump_label_apply_nops()`, and it integrates with the kernel’s generic jump-label machinery by emitting `__jump_table` records. Risks/study notes: encoding varies across microMIPS/ISA revision/config width, so toolchain/ISA mismatches would be high-impact.
