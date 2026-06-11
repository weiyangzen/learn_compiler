# Research: sources/bpf-next/drivers/infiniband/hw/erdma/Kconfig

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/erdma/Kconfig`
This is the build-time config gate for the ERDMA driver. It exposes `CONFIG_INFINIBAND_ERDMA` as a tristate, requiring `PCI_MSI`, `64BIT`, `INFINIBAND_ADDR_TRANS`, and `INFINIBAND_USER_ACCESS`. Integration role is purely configuration/build plumbing; the main note is that this driver is explicitly tied to user-access support and a 64-bit platform.
