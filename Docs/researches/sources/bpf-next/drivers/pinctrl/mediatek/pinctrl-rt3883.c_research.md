# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-rt3883.c

Source group: `group-003010-a1f28c6d539e`
Grouped report: `Docs/researches/groups/group-003010-a1f28c6d539e_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-rt3883.c`
- Purpose: RT3883-specific mux driver on top of the MTMIPS generic core, covering more complex PCI and Ethernet muxing than RT2880/RT305x.
- Important symbols/configuration: UARTF field macros, PCI field macros (`RT3883_GPIO_MODE_PCI_MASK/SHIFT`), LNA A/G fields, group tables for `pci`, `ge1`, `ge2`, `lna a`, `lna g`.
- Dependencies: `pinctrl-mtmips.h`, OF platform APIs, MTMIPS core.
- Integration role: contributes SoC data so the generic MTMIPS layer can program the RT3883 system-controller mux registers.
- Risks: PCI exposes four function values over one field (`pci-dev`, `pci-host2`, `pci-host1`, `pci-fnc`), so mistakes here can fundamentally alter board role. As with RT305x, the OF match table includes `"ralink,rt2880-pinmux"`, which is worth validating against intended binding behavior.
- Study notes: compared with the other Ralink tables, this one shows the main value of the generic core: different SoCs vary only in declarative mux tables, while the register programming model stays the same.
