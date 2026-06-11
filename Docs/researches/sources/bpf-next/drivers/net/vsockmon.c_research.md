# Research: sources/bpf-next/drivers/net/vsockmon.c

Source group: `group-002715-9a12cace6b2e`
Grouped report: `Docs/researches/groups/group-002715-9a12cace6b2e_research.md`

## `sources/bpf-next/drivers/net/vsockmon.c`
- Purpose: minimal monitoring netdevice for AF_VSOCK traffic, analogous to `nlmon` for netlink. It exposes vsock packets via a synthetic link type.
- Important symbols/config: `struct vsockmon`, `vsockmon_open`, `vsockmon_close`, `vsockmon_xmit`, `vsockmon_get_stats64`, `vsockmon_change_mtu`, `vsockmon_setup`, and `vsockmon_link_ops`. `DEFAULT_MTU` is derived from virtio-vsock max payload plus monitor header size.
- Dependencies/integration: depends on `vsock_tap` registration APIs, rtnl link registration, AF_VSOCK UAPI header format, and per-cpu lightweight stats helpers.
- Risks: functionality is intentionally small, so correctness hinges on lifecycle pairing of `vsock_add_tap`/`vsock_remove_tap` and MTU validation against `struct af_vsockmon_hdr`. The transmit path drops all outgoing SKBs after counting them, which is expected for a monitor device but easy to misread.
- Study notes: this file is a good example of a pure observation device: open/close wires a tap, tx is a sink, and stats are receive-side mirror counts.
