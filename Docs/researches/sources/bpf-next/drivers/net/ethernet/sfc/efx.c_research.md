# Research: sources/bpf-next/drivers/net/ethernet/sfc/efx.c

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/efx.c`
- Purpose: top-level PCI/netdev driver entry for the SFC family, covering probe/remove, netdev registration, PM hooks, IRQ moderation configuration, XDP attachment, queue stats, and module registration for both EF10 and EF100 PCI drivers.
- Key symbols: `efx_probe_all()` / `efx_remove_all()` orchestrate NIC/port/filter/channel bring-up and teardown; `efx_net_open()` / `efx_net_stop()` are ndo start/stop; `efx_register_netdev()` wires `efx_netdev_ops` and `efx_stat_ops`; `efx_pci_probe()` / `efx_pci_remove()` are the PCI lifecycle; `efx_pci_sriov_configure()` forwards SR-IOV changes into NIC-type hooks.
- Dependencies: pulls together nearly all driver subsystems: channels, RX/TX common code, SR-IOV, devlink, MCDI, XDP, PM, MTD, and per-NIC `type` callbacks.
- Integration role: this is the central coordinator; almost every subsystem in the subset hangs off `struct efx_nic_type` callbacks invoked here.
- Risks: many multi-stage probe paths with nested cleanup; PM/reset/SR-IOV/devlink interactions depend on careful state sequencing; module init registers two PCI drivers, so unload order matters.
- Study notes: read probe in layers: `efx_pci_probe()` -> `efx_pci_probe_post_io()` -> `efx_pci_probe_main()` -> `efx_probe_all()`. The `efx_nic_type` callback table is the real architecture boundary.
