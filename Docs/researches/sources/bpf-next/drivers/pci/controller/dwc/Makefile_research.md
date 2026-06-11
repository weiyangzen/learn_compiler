# Research: sources/bpf-next/drivers/pci/controller/dwc/Makefile

Source group: `group-002946-f2a42675778a`
Grouped report: `Docs/researches/groups/group-002946-f2a42675778a_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/Makefile`
- Purpose: Kbuild manifest for Synopsys DesignWare PCIe controller glue drivers in `drivers/pci/controller/dwc`.
- Important configuration: each `obj-$(CONFIG_...) += ...` ties one SoC/feature driver to a Kconfig symbol. Core split is `pcie-designware.o`, host support, EP support, platform glue, and optional `pcie-designware-debugfs.o`.
- Integration role: this file is the dispatch point that decides which glue drivers and shared helpers are compiled into the kernel or module set.
- Notable build rules:
  - Keystone is special-cased: ARM32 uses `CONFIG_PCI_KEYSTONE` without module support, non-ARM32 uses `CONFIG_PCI_KEYSTONE_TRISTATE`.
  - `pcie-al.o` and `pcie-hisi.o` may be force-built on `ARM64` when both `CONFIG_ACPI` and `CONFIG_PCI_QUIRKS` are enabled, because their ACPI quirks must exist even when DT-specific config options are off.
- Risks/study notes: the ACPI conditional build block means feature presence is not purely controlled by the obvious driver Kconfig; review both DT and ACPI paths before assuming a driver is absent.
