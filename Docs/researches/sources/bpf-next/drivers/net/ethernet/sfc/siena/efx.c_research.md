# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/efx.c

Source group: `group-002644-fde9f5f5b6d7`
Grouped report: `Docs/researches/groups/group-002644-fde9f5f5b6d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/efx.c`
- Purpose: main Siena PCI/netdev driver entry point: probe/remove, net_device ops, module params, PM hooks, notifier wiring, and netdev registration.
- Important symbols: module params (`interrupt_mode`, `rss_cpus`, `efx_separate_tx_channels`, IRQ moderation defaults, `phy_flash_cfg`, `debug`), lifecycle functions `efx_pci_probe()`, `efx_pci_remove()`, `efx_register_netdev()`, `efx_net_open()/stop()`, XDP entrypoints.
- Dependencies: orchestrates `efx_common`, `efx_channels`, MCDI/port helpers, SR-IOV hooks, MTD, PTP, and type-specific ops through `efx->type`.
- Integration role: bridges PCI discovery to a registered Linux netdev, sets feature flags/XDP capability, manages associated multi-function devices via primary/secondary lists, and installs the ethtool/netdev ops tables.
- Risks: error unwinding is deep and stateful; probe retries and reset-pending checks can mask timing bugs; XDP setup is constrained by MTU and prior `rxq_info` failures; PM resume path must re-enable device, reset, init, then thaw in the right order.
- Study notes: trace the happy path as `efx_pci_probe()` -> `efx_siena_init_struct()` -> `efx_siena_init_io()` -> `efx_pci_probe_post_io()` -> `efx_register_netdev()`. Most runtime behavior then enters via `ndo_open`, ethtool ops, or reset work.
