# Research: sources/bpf-next/drivers/net/ethernet/ti/cpts.c

Source group: `group-002667-a5862975ae1d`
Grouped report: `Docs/researches/groups/group-002667-a5862975ae1d_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/cpts.c`
- Purpose: TI CPTS/PTP hardware clock driver. It reads timestamp FIFO events, exposes a PHC via `ptp_clock_info`, and matches RX/TX packet timestamps to PTP packets.
- Important symbols: `cpts_fifo_read()` drains hardware events into a software pool; `cpts_update_cur_time()` forces `TS_PUSH` and synchronizes system/PHC reads; `cpts_ptp_*` implement PHC adjust/get/set; `cpts_rx_timestamp()` and `cpts_tx_timestamp()` classify PTP packets and attach hardware timestamps.
- Configuration/state: event recycling uses `CPTS_MAX_EVENTS`, `CPTS_EVENT_RX_TX_TIMEOUT`, `ov_check_period`; clock conversion uses `cyclecounter`/`timecounter`, `cc.mult`, `cc.shift`, and DT overrides `cpts_clock_mult`/`cpts_clock_shift`.
- Dependencies: Linux PTP core, `ptp_classify_raw()`/`ptp_parse_header()`, `clk_*`, device tree clock mux/provider helpers, skb timestamp APIs, and the register layout/macros from `cpts.h`.
- Integration role: shared timestamp engine for TI Ethernet MACs; exported helpers let another driver create/register the CPTS instance and call RX/TX timestamp hooks and interrupt handling.
- Risks: matching TX/RX timestamps depends on `message_type + sequence_id + event_type`, so delayed/missing FIFO events can leave stale queue entries; code mixes IRQ-driven and poll-driven modes; `cpts_find_ts()` takes `ev_type` but does not use it directly, relying on the encoded `skb_mtype_seqid`.
- Study notes: the critical flow is `TS_PUSH -> cur_timestamp -> timecounter_read()` for PHC time and `event FIFO -> cpts->events -> skb matching` for packet timestamps.
