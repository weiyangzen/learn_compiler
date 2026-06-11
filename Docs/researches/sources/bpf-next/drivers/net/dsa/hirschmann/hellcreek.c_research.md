# Research: sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek.c

Source group: `group-002365-8f2f2bff162d`
Grouped report: `Docs/researches/groups/group-002365-8f2f2bff162d_research.md`

## `sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek.c`
- Purpose: main DSA driver for Hirschmann Hellcreek TSN switches, covering hardware detection, VLAN/FDB management, bridge/STP behavior, devlink resources/regions, taprio/Qbv offload, and platform-driver lifecycle.
- Important symbols/config:
  `struct hellcreek_counter[]` defines ethtool stats.
  Core helpers include `hellcreek_detect()`, `hellcreek_setup()`, VLAN helpers (`hellcreek_apply_vlan()` etc.), FDB helpers, `hellcreek_port_setup_tc()`, and `hellcreek_probe()`.
  `hellcreek_ds_ops` wires DSA, PTP, hwtstamp, bridge, VLAN, FDB, and taprio callbacks together.
- Dependencies: local headers, DSA core, bridge/VLAN APIs, devlink, taprio offload APIs, MMIO polling, and platform data from OF match.
- Integration role: central policy/control layer for the switch. It configures baseline switch state, uses local PTP/timestamp modules for time-sensitive features, and exposes rich management/state surfaces via devlink and ethtool.
- Risks:
  VLAN awareness is global (`ds->vlan_filtering_is_global = true`), so mixed per-port filtering modes are intentionally unsupported.
  FDB lookup scans hardware linearly and uses documented vendor workarounds for pointer reset; this is simple but potentially expensive and hardware-fragile.
  `hellcreek_port_prechangeupper()` appears to use `used = used && test_bit(...)`, starting from `true`; it effectively rejects only if every other user port already has that VID bitmap bit set, which may or may not match the intended “same VLAN on multiple standalone ports” restriction.
  Taprio start logic depends on software-tracked PTP time and delayed work when base time is too far out.
- Study notes: read `hellcreek_setup()` first, then the VLAN/FDB sections, then taprio scheduling. The driver uses shadow copies (`swcfg`, `vidmbrcfg`, per-port `ptcfg`) heavily, so state updates are usually write-through cached.
