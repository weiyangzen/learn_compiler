# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/debug.c

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/debug.c`
- Purpose: debugfs and trace support: counter dumps, RX stats, TX power loop info, ad hoc PDS upload, and raw HIF message injection.
- Important symbols: `wfx_debug_init()`, `wfx_counters_show()`, `wfx_rx_stats_show()`, `wfx_tx_power_loop_show()`, `wfx_send_pds_write()`, `wfx_send_hif_msg_*()`, and tracepoint symbol-name helpers.
- Integration/risk/study notes: depends on MIB getters, `wfx_send_pds()`, `wfx_cmd_send()`, and `traces.h`. Major risk is the raw `send_hif_msg` debugfs interface: it lets privileged users inject firmware requests directly, so it is powerful but brittle. Good study point for runtime introspection surfaces.
