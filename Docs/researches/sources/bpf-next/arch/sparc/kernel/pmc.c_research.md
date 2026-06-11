# Research: sources/bpf-next/arch/sparc/kernel/pmc.c

Source group: `group-000890-4b9d8396e711`
Grouped report: `Docs/researches/groups/group-000890-4b9d8396e711_research.md`

## `sources/bpf-next/arch/sparc/kernel/pmc.c`
- Purpose: simple power-management controller driver for SPARCstation Voyager that installs a CPU idle callback.
- Important symbols: `pmc_swift_idle()` sets `PMC_IDLE_ON` in `PMC_IDLE_REG`; `pmc_probe()` maps the device register block and assigns `sparc_idle` unless `PMC_NO_IDLE` is defined.
- Dependencies/config: OF match on `"SUNW,pmc"`, SBus byte accessors, optional debug LED/idle disable compile-time flags.
- Integration role: lightweight platform driver that affects system idle behavior once probed.
- Risks: global `regs` and global `sparc_idle` replacement make this effectively singleton; no remove/unmap path is shown.
- Study notes: the file is intentionally minimal and uses compile-time debug hooks rather than runtime controls.
