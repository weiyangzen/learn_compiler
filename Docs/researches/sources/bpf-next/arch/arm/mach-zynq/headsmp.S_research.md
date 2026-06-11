# Research: sources/bpf-next/arch/arm/mach-zynq/headsmp.S

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-zynq/headsmp.S`
- Purpose: tiny secondary trampoline placed at address 0 for Zynq secondary CPU boot.
- Important symbols: `zynq_secondary_trampoline`, writable word `zynq_secondary_trampoline_jump`, and end marker `zynq_secondary_trampoline_end`.
- Dependencies/integration: `platsmp.c` copies this trampoline to physical 0 and patches the jump target.
- Risks/study notes: start address must be aligned and accessible at low memory; BE8 handling is explicit.
