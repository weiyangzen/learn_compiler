# Research: sources/bpf-next/drivers/net/dsa/xrs700x/xrs700x.c

Source group: `group-002377-e4315d631945`
Grouped report: `Docs/researches/groups/group-002377-e4315d631945_research.md`

## `sources/bpf-next/drivers/net/dsa/xrs700x/xrs700x.c`
- Purpose: shared DSA core for Arrow SpeedChips XRS7003/7004 family. It handles device detection, regmap field setup, reset, per-port setup, MIB polling/stats, STP/bridge state, phylink speed programming, and HSR/PRP offload.
- Important symbols: exported `xrs700x_info` descriptors; `xrs700x_mibs[]` maps hardware counters to ethtool/rtnl stats; `xrs700x_setup_regmap_range()` allocates `regmap_field`s; `xrs700x_setup`, `xrs700x_port_setup`, `xrs700x_port_stp_state_set`, `xrs700x_bridge_join/leave`, `xrs700x_hsr_join/leave`, `xrs700x_switch_alloc/register` are the core entrypoints.
- Dependencies/integration: depends heavily on regmap/regmap-field, DSA, phylink, delayed work for MIB polling, and HSR helpers. Bus frontends allocate `struct xrs700x`, initialize `regmap`, then call `xrs700x_switch_register()`.
- Risks: HSR/PRP offload is narrow: only ports 1/2, only HSR v1 / PRP v1, and it mutates user netdev features dynamically. `xrs700x_mac_config()` and `xrs700x_mac_link_down()` are empty, so link programming is intentionally minimal and concentrated in `mac_link_up()` and STP state.
- Study notes: this driver is much more regmap-centric than VSC73xx. The HSR support is notable because it installs inbound policy filters for BPDU and supervision traffic rather than relying only on generic bridge forwarding rules.
