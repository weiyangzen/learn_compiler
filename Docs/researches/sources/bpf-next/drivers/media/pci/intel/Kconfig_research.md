# Research: sources/bpf-next/drivers/media/pci/intel/Kconfig

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/intel/Kconfig`
- Purpose: top-level Intel media PCI Kconfig plus helper-library entry for `IPU_BRIDGE`.
- Important configuration: sources `ipu3`, `ipu6`, and `ivsc` subtrees; defines `CONFIG_IPU_BRIDGE` with `ACPI` and `I2C` dependencies.
- Integration: `IPU_BRIDGE` is a helper library for Windows-designed ACPI camera topologies and is used by Intel camera drivers rather than being a standalone capture driver.
- Study note: the help text frames it as a bridge layer for systems with incomplete native firmware graph data.
