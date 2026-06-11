# Research: sources/bpf-next/drivers/net/tun.c

Source group: `group-002706-ccdae04d2a05`
Grouped report: `Docs/researches/groups/group-002706-ccdae04d2a05_research.md`

## `sources/bpf-next/drivers/net/tun.c`
- Purpose: full TUN/TAP character-device and netdevice driver, bridging userspace file/socket I/O with kernel networking. Core state lives in `struct tun_file` (per-open queue/socket/NAPI/XDP RXQ) and `struct tun_struct` (per-device queues, filters, flow steering, XDP/BPF programs, ethtool state, ownership/persistence).
- Important symbols/configuration: queue selection and flow cache (`tun_flow_*`, `tun_select_queue`, `MAX_TAP_QUEUES`, `MAX_TAP_FLOWS`); ingress/egress data paths (`tun_get_user`, `tun_do_read`, `tun_net_xmit`, `tun_xdp_xmit`, `tun_xdp_one`); lifecycle/control (`tun_attach`, `__tun_detach`, `tun_set_iff`, `__tun_chr_ioctl`); feature flags (`IFF_*`, `TUN_FEATURES`, `TUN_USER_FEATURES`), NAPI/XDP/BPF hooks, TAP MAC filter (`tap_filter`).
- Dependencies/integration/risk/study notes: depends heavily on net/core, `usb?` no, `virtio_net_hdr` helpers from [tun_vnet.h](/home/sansha/Github/learn_compiler/sources/bpf-next/drivers/net/tun_vnet.h), BPF/XDP, RCU, rtnl, ptr_ring, ethtool, miscdevice, and netlink link ops. Integration role is both `/dev/net/tun` ABI and `rtnl_link_ops` provider. Main risks are concurrency/refcount mistakes across RCU+rtnl+socket refs, queue detach/reattach edge cases, and subtle split data paths for skb vs XDP vs NAPI-frags; best study path is `tun_chr_open` → `TUNSETIFF`/`tun_set_iff` → `tun_attach` → `tun_get_user`/`tun_do_read`.
