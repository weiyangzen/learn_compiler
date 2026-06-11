# Research: sources/bpf-next/arch/mips/include/asm/mach-cobalt/cobalt.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-cobalt/cobalt.h`
Purpose: basic Cobalt board-ID and machine-control declarations. `cobalt_board_id`, `COBALT_BRD_ID_*`, `cobalt_machine_halt`, and `cobalt_machine_restart` integrate board detection with reboot/halt paths. Risks/study: the header is intentionally small; any board-specific behavior comes from the ID values.
