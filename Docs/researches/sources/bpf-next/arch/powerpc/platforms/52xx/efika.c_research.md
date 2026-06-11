# Research: sources/bpf-next/arch/powerpc/platforms/52xx/efika.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/52xx/efika.c`
Purpose: board file for the Efika 5K2, notable for RTAS-mediated PCI config and system services. Important symbols: RTAS PCI ops (`rtas_read_config`, `rtas_write_config`), `efika_pcisetup()` building a PCI hose from DT, `efika_show_cpuinfo()`, PM wake GPIO preparation, `efika_setup_arch()`, and `efika_probe()` matching the root `model` string and setting DMA modes plus `pm_power_off = rtas_power_off`. Dependencies include RTAS, MPC52xx common-device mapping/PM helpers, and optional PCI. Integration role: machine definition routes restart/halt/RTC/progress hooks to RTAS instead of the usual SoC mechanisms. Risks/study notes: machine matching is string-based on root `model`, and PCI access depends entirely on RTAS calls rather than native host-bridge logic.
