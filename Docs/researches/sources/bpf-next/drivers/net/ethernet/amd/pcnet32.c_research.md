# Research: sources/bpf-next/drivers/net/ethernet/amd/pcnet32.c

Source group: `group-002387-b06b1ce4deaf`
Grouped report: `Docs/researches/groups/group-002387-b06b1ce4deaf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/pcnet32.c`
Legacy AMD PCnet32/PCnetPCI Ethernet driver covering PCI plus an older VLB probe path; it defines chip/register constants, ring/init-block layouts, `pcnet32_access` backends for word vs dword I/O, and the full netdev/ethtool/MII lifecycle (`pcnet32_probe1`, `pcnet32_open`, `pcnet32_start_xmit`, `pcnet32_interrupt`, `pcnet32_poll`, `pcnet32_restart`). Integration is classic Linux NIC style: coherent DMA rings, NAPI for Rx/Tx cleanup, ethtool ring/link/self-test support, watchdog/media polling, and multicast/MII control wired into `net_device_ops`/`ethtool_ops`. Visible risks: the VLB path passes `pdev == NULL` into code that later dereferences `lp->pci_dev`/`pdev->dev` for DMA allocations and naming, so non-PCI support appears structurally unsafe here; ring resizing/restart paths are subtle and rely on strict ownership barriers; `tx_start_pt` is exposed as a module parameter but has no visible effect in this file.
