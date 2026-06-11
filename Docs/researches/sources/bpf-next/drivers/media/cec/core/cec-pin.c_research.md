# Research: sources/bpf-next/drivers/media/cec/core/cec-pin.c

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/cec/core/cec-pin.c`
- Purpose: software CEC bus implementation over generic pin ops, including transmit/receive timing state machine, optional IRQ-assisted monitoring, glitch/error injection, and adapter glue.
- Important symbols: timing constants, `states[]` metadata, low/high/read helpers, RX/TX error injection helpers, state handlers `cec_pin_tx_states` and `cec_pin_rx_states`, hrtimer callback `cec_pin_timer`, worker thread `cec_pin_thread_func`, adapter ops (`cec_pin_adap_*`), and `cec_pin_allocate_adapter`.
- Dependencies/integration: depends on `cec-pin-priv.h`, hrtimers, kthreads, adapter callbacks into `cec-adap.c` (`cec_received_msg_ts`, `cec_transmit_attempt_done_ts`, pin-event queueing), and optional driver-provided GPIO-like pin ops.
- Risks: microsecond timing, state transitions, and IRQ/timer handoff are highly fragile; monitor-pin sampling changes timer cadence; many paths purposely manipulate line state and inject malformed timings.
- Study notes: this is effectively a software PHY. Follow `cec_pin_adap_transmit` -> timer state machine -> worker thread completion to see how a driver using `cec_pin_allocate_adapter` delegates bus protocol entirely to the core.
