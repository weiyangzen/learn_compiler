# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_mm.c

Source group: `group-002599-37462a21dcdc`
Grouped report: `Docs/researches/groups/group-002599-37462a21dcdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_mm.c`
- Purpose: MAC Merge / frame preemption control plane for TSN-capable Ocelot variants, exposing ethtool MM config/state and reacting to MM status IRQs.
- Important symbols/config: verification-state helpers, per-port `struct ocelot_mm_state`, `QSYS_PREEMPTION_CFG_P_QUEUES`, `DEV_MM_*` status/config fields, QSGMII-at-1G workaround in `ocelot_port_update_active_preemptible_tcs()`.
- Dependencies/integration: uses `fwd_domain_lock`, per-port MM registers via `ocelot_port_readl/rmwl/writel`, global queue config via `ocelot_rmw_rix`, and switch ops `tas_guard_bands_update`.
- Behavior: `ocelot_port_set_mm()` translates ethtool config to hardware bits, updates fragment size, and handles the “disable TX preemption must ACK sticky before clearing tx_enabled” corner case; `ocelot_port_get_mm()` reads live config/state and refreshes sticky-driven status.
- Risks/study notes: active preemptible TCs are deliberately forced to zero unless TX preemption is active and, for QSGMII, link speed is 1G; MM IRQ handling is skipped entirely for ports with `tx_enabled == false`, so the disable-time explicit ACK is critical to avoid storms.
