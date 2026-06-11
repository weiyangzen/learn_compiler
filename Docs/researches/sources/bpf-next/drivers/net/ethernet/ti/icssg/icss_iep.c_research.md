# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icss_iep.c

Source group: `group-002667-a5862975ae1d`
Grouped report: `Docs/researches/groups/group-002667-a5862975ae1d_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icss_iep.c`
- Purpose: ICSSG IEP/PTP clock driver for TI industrial Ethernet blocks, including PHC, PPS, perout, external timestamp capture, and SoC-specific register maps.
- Important symbols: `icss_iep_gettime()/settime()`, `icss_iep_ptp_*`, `icss_iep_perout_enable_hw()`, `icss_iep_pps_enable()`, `icss_iep_extts_enable()`, and client acquisition helpers `icss_iep_get()/put()`.
- Configuration: platform data tables (`am654`, `am57xx`, `am335x`) define register offsets and feature flags such as 64-bit counter, slow compensation, and shadow mode; compare/sync registers drive PPS/perout.
- Dependencies: PTP core, regmap, direct MMIO for time-critical reads/writes, clocks, OF platform probing, workqueues, and IRQ handling for compare events.
- Integration role: reusable IEP timer service for ICSSG firmware and Ethernet drivers. It can operate standalone, or delegate clock operations to firmware-specific callbacks via `struct icss_iep_clockops`.
- Risks: `icss_iep_ptp_adjfine()` computes `cyc_count /= ppb` with no visible zero-ppb fast path, so neutral frequency adjustments need careful scrutiny; PPS/perout state is mutually exclusive and serialized by `ptp_clk_mutex`; timing-sensitive code intentionally bypasses regmap in places.
- Study notes: separate the “raw counter/compensation engine” from the “PTP-facing features.” Shadow mode is only enabled when a `cycle_time_ns` is supplied.
