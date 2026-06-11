# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/trans.c

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/trans.c`
- Purpose: QLINK control transport layer on top of bus TX/RX, handling synchronous command/response matching and asynchronous event queueing.
- Important symbols: `qtnf_trans_send_cmd_with_resp`, `qtnf_trans_signal_cmdresp`, `qtnf_trans_handle_rx_ctl_packet`, `event_queue`, `curr_cmd.seq_num`.
- Dependencies: SKBs, completions, spinlocks, bus TX hook `qtnf_bus_control_tx`, and QLINK message headers from `qlink.h`.
- Integration role: central dispatcher between raw received control packets and higher-level command/event machinery. It serializes one in-flight sync command through `bus->trans.curr_cmd`.
- Risks: only one synchronous command can be pending. Length/type checks are basic but correct; malformed packets are dropped. Timeout or signal interruption can leave late responses arriving and being logged as unexpected. Event queue overflow drops events.
- Study notes: response matching is purely by sequence number and current wait state; command ID is not rechecked in `qtnf_trans_signal_cmdresp`.
