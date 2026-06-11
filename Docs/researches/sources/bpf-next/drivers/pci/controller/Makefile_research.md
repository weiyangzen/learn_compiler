# Research: sources/bpf-next/drivers/pci/controller/Makefile

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/Makefile`
- Purpose: build map for controller drivers and shared controller subdirectories.
- Important contents: direct object bindings for many SoC drivers, unconditional inclusion of `dwc/`, `mobiveil/`, and `plda/`, plus ACPI quirk-driven always-built ARM64 objects under `CONFIG_ACPI && CONFIG_PCI_QUIRKS`.
- Dependencies/integration: Kconfig symbols feed object selection one-for-one; `PCI_HOST_COMMON` builds `pci-host-common.o`, while IP-family directories contribute further glue/core layers.
- Risks/study notes: the ARM64 ACPI quirk block is notable because it builds vendor files even when the DT driver option is off, so those sources contain shared ECAM quirk logic beyond pure DT probing.
