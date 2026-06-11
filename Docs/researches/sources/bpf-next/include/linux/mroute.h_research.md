# Research: sources/bpf-next/include/linux/mroute.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/mroute.h`
- IPv4 multicast-routing interface: socket option entrypoints, ioctl hooks, route lookup, config-dependent stubs, and the IPv4-specific `mfc_cache` wrapper around common multicast forwarding state.
- Important symbols: `ip_mroute_setsockopt()`, `ipmr_ioctl()`, `ipmr_get_route()`, `struct mfc_cache`, `ipmr_rule_default()`, `VIFF_STATIC`.
- Integration role: IPv4 multicast routing code layers on `mroute_base.h` common types while exposing protocol-specific socket/ioctl interfaces.
- Risks/study notes: heavy `CONFIG_IP_MROUTE` fallback behavior means callers must tolerate `-ENOPROTOOPT`/`-ENOIOCTLCMD` stubs. `mfc_cache` depends on `_c` being first for casting to `struct mr_mfc`.
