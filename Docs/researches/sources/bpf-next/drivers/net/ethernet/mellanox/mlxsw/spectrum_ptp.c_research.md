# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_ptp.c

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_ptp.c`
- Purpose: Precision Time Protocol support for Spectrum-1 and Spectrum-2+, including PHC registration, timestamp capture/delivery, hardware timestamp configuration, trap setup, port shaping, and PTP stats.
- Important symbols: Spectrum-1 clock/state (`mlxsw_sp1_ptp_clock_*`, `mlxsw_sp1_ptp_*`) versus Spectrum-2 clock/state (`mlxsw_sp2_ptp_clock_*`, `mlxsw_sp2_ptp_*`), packet parser `mlxsw_sp_ptp_parse()`, and global trap setup `mlxsw_sp_ptp_traps_set()`.
- Spectrum-1 model: timestamps and packets arrive separately and are matched in an `rhltable` keyed by `(port, message type, sequence id, domain, ingress)`; unmatched pieces are garbage-collected. The PHC is built on cyclecounter/timecounter over FRC reads, with overflow work and per-port shaper configuration for supported link speeds.
- Spectrum-2 model: CQE carries a condensed UTC timestamp, reconstructed from hardware UTC registers; per-port enable/disable is reference-counted at device scope, with one shared `kernel_hwtstamp_config`.
- Dependencies: Linux PTP core, timecounter/clocksource helpers, delayed work, raw packet PTP parsing/classification, multiple Spectrum registers (`MTUTC`, `MTPPS`, `MTPPPC`, `MTPCPC`, `MOGCR`, `QPSC`, `QEEC`, `MTPTPT`), and Rx/Tx packet paths.
- Integration role: bridges ASIC-specific timestamp transport to Linux PHC and SO_TIMESTAMPING interfaces; also exposes per-port stats on Spectrum-1.
- Risks: Spectrum-1 unmatched packet/timestamp matching is concurrency-sensitive and bounded only by GC timing and a hard collision-list length threshold; Spectrum-2 uses one global enable/config state, so mixed per-port policies are intentionally collapsed. Parsing-depth changes are tied to timestamp enablement on Spectrum-1.
- Study notes: treat Spectrum-1 and Spectrum-2 as separate designs sharing only the user-facing API. The most important internal difference is “match trapped packet to later FIFO timestamp” vs “timestamp already in CQE”.
