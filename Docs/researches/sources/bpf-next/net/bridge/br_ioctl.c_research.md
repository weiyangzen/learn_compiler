# Research: sources/bpf-next/net/bridge/br_ioctl.c

Source group: `group-004038-e537d431cf2d`
Grouped report: `Docs/researches/groups/group-004038-e537d431cf2d_research.md`

## `sources/bpf-next/net/bridge/br_ioctl.c`
Purpose: legacy bridge ioctl compatibility layer, including old `brctl`-style bridge/port/FDB operations and SIOC* dispatch.

- `get_bridge_ifindices`, `get_port_ifindices`, and `get_fdb_entries` expose bridge enumeration and legacy FDB dumping (`struct __fdb_entry`) to userspace.
- `br_dev_read_uargs` abstracts 32-bit compat vs native ioctl argument decoding for the deprecated `SIOCDEVPRIVATE` interface.
- `br_dev_siocdevprivate` handles legacy per-bridge commands such as add/del interface, get bridge info, get port list/info, set timing/STP/path-cost parameters, and dump FDB entries. It uses capability checks and mostly assumes `rtnl_lock` is already held by the caller.
- `old_deviceless` covers older device-less commands like get version, get bridges, add bridge, and delete bridge.
- `br_ioctl_stub` is the top-level dispatcher for `SIOCGIFBR`, `SIOCSIFBR`, `SIOCBRADDBR`, `SIOCBRDELBR`, `SIOCBRADDIF`, and `SIOCBRDELIF`; it normalizes `ifr_name`, acquires `rtnl_lock`, validates target devices, and forwards to bridge helpers.
- Integration role: thin control-plane wrapper over bridge core APIs in [br_if.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_if.c), [br_fdb.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_fdb.c), and STP configuration helpers.
- Risks/study notes: this is explicitly deprecated compatibility code; ABI details matter (`compat_ptr`, page-sized FDB copies, `struct __bridge_info`/`__port_info` layout); error reporting is older-style and less expressive than modern netlink `extack`.
