# Research: sources/bpf-next/arch/arm64/include/asm/unistd32.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/unistd32.h`
Purpose: compat/AArch32 syscall-number shim.

Important symbols/configuration: includes `asm/unistd_32.h` and aliases `__NR_sync_file_range2` to `__NR_arm_sync_file_range`.

Dependencies/integration: used by compat code needing legacy 32-bit syscall numbering.

Risks/study notes: purely ABI glue; renumbering or removing the alias would break old userspace expectations.
