# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_mirror.c

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_mirror.c`
- Purpose: manages the small hardware mirror-probe pool (`SPX5_MIRROR_PROBE_MAX` = 3) for TC matchall mirroring, including probe allocation, source-port membership, monitor-port programming, and stats reporting.
- Important symbols: `sparx5_mirror_get()` picks a reusable/free probe; `sparx5_mirror_add()`/`sparx5_mirror_del()` program ANA/QFWD registers; direction is encoded as `SPX5_MIRROR_INGRESS`/`SPX5_MIRROR_EGRESS`; monitor-port registers are offset by `SPX5_QFWD_MP_OFFSET`.
- Dependencies: low-level register accessors `spx5_rd/spx5_rmw`, chip variant check `is_sparx5()`, TC bookkeeping type `struct sparx5_mall_entry`, and `sparx5_get_stats64()` / `flow_stats_update()`.
- Integration role: this is the hardware backend used by matchall `FLOW_ACTION_MIRRED` in `sparx5_tc_matchall.c`; the selected probe index is stored in `entry->mirror.idx`.
- Risks: only 3 probes exist; probe reuse is constrained to same direction+monitor port; source port cannot also be a monitor port; membership bitmaps assume “front ports” and split across 32-bit registers; stats are derived from whole-port RX/TX deltas, not dedicated mirror counters.
- Study notes: deletion disables direction and sets the monitor port to `n_ports` as a sentinel; `sparx5_mirror_port_add/del()` use `do_div()` to choose low/high bitmap register.
