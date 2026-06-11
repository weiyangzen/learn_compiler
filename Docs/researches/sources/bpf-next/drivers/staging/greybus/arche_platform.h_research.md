# Research: sources/bpf-next/drivers/staging/greybus/arche_platform.h

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/arche_platform.h`
- Purpose: shared state enum and exported control APIs between Arche parent and APB child drivers.
- Important symbols: `enum arche_platform_state`, `arche_apb_init()/exit()`, `apb_ctrl_*()` prototypes.
- Dependencies/integration: included by both `arche-platform.c` and `arche-apb-ctrl.c`.
- Risks: very small surface; correctness depends on both sides interpreting `enum arche_platform_state` identically.
- Study notes: state values are the contract for sysfs-visible transitions in both drivers.
