# Research: sources/bpf-next/net/ethtool/linkmodes.c

Source group: `group-004059-949fef87abe9`
Grouped report: `Docs/researches/groups/group-004059-949fef87abe9_research.md`

## `sources/bpf-next/net/ethtool/linkmodes.c`
- Purpose: generic-netlink GET/SET path for advertised/peer link modes and related negotiated parameters such as autoneg, speed, lanes, duplex, master/slave config, and rate matching.
- Important symbols: `linkmodes_prepare_data()` populates `ethtool_link_ksettings` and suppresses `lanes` if driver lacks `cap_link_lanes_supported`. `ethnl_auto_linkmodes()` recomputes advertised modes from requested speed/lanes/duplex when autoneg is on and no explicit bitset was supplied. `ethnl_update_linkmodes()` is the main mutation helper. `ethnl_check_linkmodes()` validates master/slave and lane values.
- Dependencies: `bitset.h` for named bitset encoding, `link_mode_names` / `link_mode_params`, and `set_link_ksettings`/`get_link_ksettings` ethtool ops.
- Integration role: richer netlink replacement for legacy link mode ioctls, including compact/non-compact bitset encoding and explicit notification command `ETHTOOL_MSG_LINKMODES_NTF`.
- Risks: correctness depends on alignment between `link_mode_names`, `link_mode_params`, and kernel bit positions. The auto-advertising rewrite can surprise callers if they change speed/duplex under autoneg without supplying explicit `OURS` bitset. Lanes handling has driver-capability-dependent semantics.
- Study notes: compare this file with `linkinfo.c`; both mutate `ethtool_link_ksettings`, but `linkmodes.c` owns the bitset-heavy part and extra policy validation.
