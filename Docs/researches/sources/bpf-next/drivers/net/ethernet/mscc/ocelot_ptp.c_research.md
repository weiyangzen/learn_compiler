# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_ptp.c

Source group: `group-002599-37462a21dcdc`
Grouped report: `Docs/researches/groups/group-002599-37462a21dcdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_ptp.c`
- Purpose: PHC/PTP support for Ocelot: time read/set/adjust, perout generation, hardware timestamp trap configuration, TX timestamp skb tracking, and timestamp FIFO draining.
- Important symbols/config: TOD access via `PTP_PIN_CFG` on `TOD_ACC_PIN`; `ocelot_hwstamp_set/get()` maps user hwtstamp config to trap state and per-port `ptp_cmd`; TX clone lifetime is bounded by `OCELOT_PTP_TX_TSTAMP_TIMEOUT`.
- Dependencies/integration: uses PTP core APIs, VCAP trap helpers, port TX path hooks (`ocelot_port_txtstamp_request` called from `ocelot_net.c`), `SYS_PTP_*` FIFO/status registers, and optional TAS clock adjustment hook in `ocelot->ops`.
- Behavior: two-step TX timestamping clones skbs and assigns a small hardware timestamp ID; onestep sync requests are only honored for actual Sync messages, otherwise downgraded to two-step; RX hwtstamp mode is implemented by adding/removing L2/L4 PTP trap rules.
- Risks/study notes: `ocelot_ptp_enable()` supports only `PTP_CLK_REQ_PEROUT`; timestamp matching uses `(port, ts_id, sequenceId)` and aggressively expires stale queued skbs, so lost timestamps are expected/telemetry-backed; TX timestamp reconstruction reads seconds and nanoseconds separately and has wrap-handling logic, making time-width/ordering worth reviewing when debugging edge cases.
