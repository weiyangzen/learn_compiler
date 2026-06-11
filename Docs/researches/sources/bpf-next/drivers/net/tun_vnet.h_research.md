# Research: sources/bpf-next/drivers/net/tun_vnet.h

Source group: `group-002706-ccdae04d2a05`
Grouped report: `Docs/researches/groups/group-002706-ccdae04d2a05_research.md`

## `sources/bpf-next/drivers/net/tun_vnet.h`
- Purpose: inline helper layer for the TUN virtio-net header ABI, especially endianness handling, ioctl helpers, header sizing, and skb/header translation.
- Important symbols/configuration: endianness flags `TUN_VNET_LE`/`TUN_VNET_BE`; ioctl dispatcher `tun_vnet_ioctl`; conversion helpers `tun_vnet16_to_cpu`/`cpu_to_tun_vnet16`; header marshal/unmarshal helpers `__tun_vnet_hdr_get`, `__tun_vnet_hdr_put`, `tun_vnet_hdr_tnl_to_skb`, `tun_vnet_hdr_tnl_from_skb`; guest-feature inference via `tun_vnet_hdr_guest_features`.
- Dependencies/integration/risk/study notes: tightly coupled to `tun.c` ingress/egress and to virtio-net header helpers. Cross-endian support is gated by `CONFIG_TUN_VNET_CROSS_LE`. Risk is ABI breakage from header-size/endianness mismatches and feature inference by size rather than negotiated capability; study the `TUNSETVNET*` ioctls together with `tun_get_user`/`tun_put_user`.
