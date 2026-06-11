# Research: sources/bpf-next/arch/mips/kernel/jump_label.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/jump_label.c`
Purpose: MIPS static key/jump label backend that patches NOPs into jumps and vice versa.

Key symbols/configuration: `arch_jump_label_transform()` computes either an R6 compact branch (`bc6_op`) or classic jump (`j_op` / `mm_j32_op`) depending on ISA and `CONFIG_CPU_MICROMIPS`. `jump_label_apply_nops()` initializes module entries.

Dependencies/integration: uses `struct jump_entry`, `union mips_instruction`, `text_mutex`, ISA-mode helpers (`msk_isa16_mode`), and icache flushing.

Risks/study notes: target alignment and jump-range checks are enforced with `BUG_ON`/`WARN_ON`; bad module placement or target selection can overflow architectural encoding limits. microMIPS writes halfwords instead of a full word.
