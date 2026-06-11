# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/main.c

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/main.c`
- Purpose: core Libertas driver runtime for the classic stack: netdev lifecycle, main thread scheduling, command/event/TX coordination, firmware setup, suspend/resume, and card add/remove.
- Key symbols: module params `lbs_debug` and `libertas_disablemesh`, global `confirm_sleep`, `lbs_thread()`, `lbs_start_iface()`, `lbs_stop_iface()`, `lbs_host_to_card_done()`, `lbs_update_mcast()`, `lbs_setup_firmware()`, `lbs_add_card()`, `lbs_remove_card()`, `lbs_start_card()`, `lbs_stop_card()`, `lbs_queue_event()`, and `lbs_notify_command_response()`.
- Dependencies/integration: depends on command, cfg80211, mesh, debugfs, and transport-provided callbacks inside `struct lbs_private`; every transport eventually feeds command responses/events/TX completion into this file’s state machine.
- Risks/study notes: concurrency is central here, especially `driver_lock`, `waitq`, response double-buffering (`resp_idx`/`resp_len[]`), and `tx_pending_len`; the main thread gates all forward progress on flags like `fw_ready`, `dnld_sent`, PS state, and command timeout state; multicast updates and interface stop paths intentionally wait for command queues to drain.
