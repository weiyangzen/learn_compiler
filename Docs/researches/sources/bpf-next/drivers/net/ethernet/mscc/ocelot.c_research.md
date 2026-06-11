# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot.c

Source group: `group-002598-6d4dbd93ebce`
Grouped report: `Docs/researches/groups/group-002598-6d4dbd93ebce_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot.c`
- Purpose: central Ocelot switch library implementation covering MAC table access, VLAN table management, bridge/LAG/multicast offload state, CPU-port injection/extraction, port MAC/phylink control, mirroring, QoS/DSCP, initialization, and reset.
- Important symbols/configuration: MACT helpers (`ocelot_mact_learn/forget/lookup/flush/dump`) serialize through `mact_lock`; VLAN handling spans `ocelot_port_vlan_filtering`, `ocelot_vlan_add/del`, `ocelot_port_set_pvid`, and the reserved VLAN range starting at `4000`; frame I/O uses `ocelot_xtr_poll_frame`, `ocelot_port_inject_frame`, IFH helpers, and separate `inj_lock`/`xtr_lock`; bridge/LAG/multicast offload is centered on PGID programming plus lists of `ocelot_multicast`, `ocelot_pgid`, and `ocelot_lag_fdb`; init/reset path is `ocelot_reset` -> `ocelot_init` -> `ocelot_init_port`.
- Dependencies: depends on regmap-backed SoC register definitions from `soc/mscc/*`, VCAP/filtering helpers, phylink/PHY APIs, DSA/bridge/switchdev abstractions, and internal ops callbacks in `struct ocelot`.
- Integration role: shared hardware support library for Ocelot-family switches. It owns most hardware programming policy while leaving board-/bus-specific pieces to other files through `ocelot->ops`, per-port wrappers, and exported symbols.
- Risks: this file is concurrency- and state-heavy. Multiple linked software views must stay consistent with hardware tables: VLAN membership list vs REW/ANA registers, PGID allocation vs MDB/FDB entries, logical port IDs vs LAG membership, bridge forwarding masks vs cut-through constraints. The VLAN reclassification workaround for 802.1ad-on-802.1Q ports is subtle but hardware-critical. Many functions modify hardware incrementally and assume roll-forward success rather than transactional rollback.
- Study notes: partition the file by subsystem, not by call order: MACT, VLAN/bridge, extraction/injection, LAG/MDB, QoS/mirroring, then init/reset. The comments around VLAN classification and reserved VLAN usage are especially important because they explain non-obvious hardware/software semantic gaps.
