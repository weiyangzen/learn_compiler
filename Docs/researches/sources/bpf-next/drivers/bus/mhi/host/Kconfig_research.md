# Research: sources/bpf-next/drivers/bus/mhi/host/Kconfig

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/mhi/host/Kconfig`
- Purpose: host-side MHI stack configuration.
- Important symbols/config: `CONFIG_MHI_BUS`, optional `CONFIG_MHI_BUS_DEBUG`, and `CONFIG_MHI_BUS_PCI_GENERIC`.
- Dependencies/integration: `CONFIG_MHI_BUS_DEBUG` requires `DEBUG_FS`; generic PCI controller support depends on both MHI bus and PCI.
- Study notes: this file cleanly separates transport-agnostic host core from a generic PCI transport/controller implementation.
