# Research: sources/bpf-next/arch/mips/lantiq/xway/sysctrl.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/xway/sysctrl.c`
Purpose: XWAY-family core MMIO mapping, PMU/CGU clock control, and large clock registration table.

Important symbols/configuration: PMU register models for legacy and AR10/GRX390 variants; helpers `ltq_pmu_enable/disable`, `cgu_enable/disable`, `pmu_enable/disable`, `usb_set_clock`, `pci_enable`, `pci_ext_enable`, `clkout_enable`; clock registration helpers `clkdev_add_pmu`, `clkdev_add_cgu`, `clkdev_add_pci`, `clkdev_add_clkout`; `ltq_soc_init()` maps PMU/CGU/EBU from DT, unprotects flash EBU buscon, registers generic and SoC-specific clocks, and sets static rates by runtime compatible matching.

Dependencies/integration: central XWAY platform bring-up file; depends on DT nodes, `clk.h` frequency helpers, and many device path strings used as `clkdev` keys.

Risks: large amount of board policy encoded in string-matched compat checks and hard-coded device names; panics if core DT nodes/resources/remaps are missing; PMU polling loops can hang/panic on hardware mismatch.

Study notes: this file is the best map of which peripherals exist on which XWAY-derived SoCs and how they are power-gated.
