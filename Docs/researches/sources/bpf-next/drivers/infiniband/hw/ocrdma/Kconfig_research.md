# Research: sources/bpf-next/drivers/infiniband/hw/ocrdma/Kconfig

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/Kconfig`
- Purpose: Kconfig entry for the Emulex OneConnect RoCE (`ocrdma`) driver.
- Important symbols/config: `CONFIG_INFINIBAND_OCRDMA` is `tristate`; depends on `ETHERNET`, `NETDEVICES`, `PCI`, `INET`; selects `NET_VENDOR_EMULEX` and `BE2NET`.
- Dependencies: explicit build/runtime tie to the Emulex Ethernet stack and IP networking.
- Integration role: gates compilation of the `ocrdma` low-level RDMA-over-Ethernet driver.
- Risks: selecting `BE2NET` hard-couples this driver to the NIC driver family; no optional SR-IOV or feature flags are exposed here.
- Study notes: help text frames it as InfiniBand-over-Ethernet support, consistent with RoCE positioning.
