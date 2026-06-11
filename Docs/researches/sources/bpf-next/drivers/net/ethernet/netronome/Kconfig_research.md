# Research: sources/bpf-next/drivers/net/ethernet/netronome/Kconfig

Source group: `group-002601-3e16650c1e1a`
Grouped report: `Docs/researches/groups/group-002601-3e16650c1e1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/Kconfig`
Purpose: Kconfig entrypoint for Netronome Ethernet drivers and feature toggles.

Important symbols/configuration:
- `NET_VENDOR_NETRONOME` gates vendor submenu visibility only.
- `NFP` is the main tristate for NFP4000/NFP6000 NIC support; depends on `PCI_MSI`, VXLAN availability, and TLS/TLS_DEVICE.
- `NFP_APP_FLOWER`, `NFP_APP_ABM_NIC`, `NFP_NET_IPSEC`, and `NFP_DEBUG` are feature toggles layered on top of `NFP`.
- `NFP` selects `NET_DEVLINK`, `CRC32`, and `DIMLIB`.

Dependencies:
- Build-time integration with PCI MSI, switchdev, XFRM offload, devlink, TLS device offload, and VXLAN.

Integration role:
- Controls which Netronome subsystems are compiled into `nfp.ko`, including TC flower, ABM NIC, and IPsec offload.

Risks:
- Several features note firmware requirements; build enablement does not imply runtime support.
- TLS dependency is strict enough that `NFP` itself is gated on TLS/TLS_DEVICE config presence.

Study notes:
- This file explains why ABM code is conditionally linked later in `nfp/Makefile`.
- `default y` on several feature booleans means many subsystems are compiled unless explicitly disabled.
