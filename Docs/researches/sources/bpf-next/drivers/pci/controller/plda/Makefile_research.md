# Research: sources/bpf-next/drivers/pci/controller/plda/Makefile

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/controller/plda/Makefile`
- Purpose: build wiring for PLDA host support.
- Important configuration: `pcie-plda-host.o` is built whenever `CONFIG_PCIE_PLDA_HOST` is enabled; platform drivers are layered on top as `pcie-microchip-host.o` and `pcie-starfive.o`.
- Integration role: confirms `pcie-plda-host.c` is the reusable core and the other `.c` files are per-SoC integrations.
- Study notes: use this with `Kconfig` to understand which objects are shared versus platform-specific.
