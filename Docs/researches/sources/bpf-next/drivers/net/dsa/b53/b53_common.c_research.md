# Research: sources/bpf-next/drivers/net/dsa/b53/b53_common.c

Source group: `group-002364-21e3c301999c`
Grouped report: `Docs/researches/groups/group-002364-21e3c301999c_research.md`

## `sources/bpf-next/drivers/net/dsa/b53/b53_common.c`
- Purpose: main B53 switch library implementing DSA switch operations, chip-family dispatch, VLAN/FDB/MDB handling, phylink hooks, ethtool stats, EEE, mirroring, and reset/setup logic.
- Important symbols: MIB descriptor tables (`b53_mibs*`), `b53_switch_ops`, `b53_phylink_mac_ops`, chip descriptors in `b53_switch_chips[]`, and many helpers around VLAN table access (`b53_set/get_vlan_entry`), ARL/FDB (`b53_arl_*`), port state, and phylink MAC configuration. `b53_switch_alloc()`, `b53_switch_detect()`, and `b53_switch_register()` form the public lifecycle API used by transport drivers.
- Dependencies/integration: consumes low-level `b53_io_ops` from transport backends, register definitions from `b53_regs.h`, device metadata from `b53_priv.h`, and plugs into DSA, phylink, devlink, ethtool, PHYLIB, and bridge/switchdev APIs. Exported symbols allow other B53 transport drivers and helpers to share the core logic.
- Integration role: this is the functional center of the B53 stack. Transport files only provide register access and bus probing; virtually all switch behavior, hardware quirks, and DSA policy live here.
- Risks: heavy chip-specific branching (`is5325`, `is63xx`, `is58xx`, etc.) means behavior can diverge sharply across SKUs. CPU-port numbering quirks (port 5 vs 8), global VLAN filtering semantics, ARL/VLAN polling timeouts, and mixed multicast/unicast ARL semantics are the main correctness hotspots.
- Study notes: start with `b53_setup()`, `b53_apply_config()`, and `b53_switch_init()` for initialization, then follow `b53_switch_ops` entry points by feature area. The `b53_chip_data` table is the quickest map from chip ID to VLAN/ARL/Jumbo/register-layout behavior.
