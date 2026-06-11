# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/main.c

Source group: `group-002828-6590b7c5efaf`
Grouped report: `Docs/researches/groups/group-002828-6590b7c5efaf_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/main.c`
- Purpose: top-level driver lifecycle, workqueue orchestration, firmware request/init, main event/command/tx/rx processing loop, netdev operations, adapter add/remove, debug dump generation, and module parameters.
- Important symbols/configuration: module params `debug_mask`, `cal_data_cfg`, `driver_mode`, `mfg_mode`, `aggr_ctrl`; lifecycle functions `mwifiex_add_card()`, `mwifiex_remove_card()`, `mwifiex_shutdown_sw()`, `mwifiex_reinit_sw()`; async firmware path `_mwifiex_fw_dpc()`; and the core `mwifiex_main_process()`.
- Dependencies: central consumer of `main.h` state, interface ops callbacks (`register_dev`, `enable_int`, `dnld_fw`, `process_int_status`, `wakeup`, `card_reset`, etc.), cfg80211 registration helpers, and transport-specific card structs for dump/reporting.
- Integration role: schedules all major runtime work. The main loop arbitrates interrupts, power-save wakeup, event/cmd response handling, pending command execution, RX offload to a dedicated workqueue, and several TX sources (regular queue, bypass queue, WMM queues).
- Risks: concurrency/state-machine complexity is the dominant risk here; correctness depends on many flags (`cmd_sent`, `data_sent`, `ps_state`, `tx_lock_flag`, `rx_processing`, `more_task_flag`) and ordered workqueue/timer behavior. Firmware-init error unwinding is multi-stage and must keep `fw_done` completion, interrupt state, and workqueue teardown consistent.
- Study notes: the TX fast path distinguishes bypass traffic for EAPOL, management frames, and TDLS; can clone skbs to report tx status for FW API v15. The file also owns device dump assembly (`dev_coredumpv`) and OF wake IRQ probing for WoWLAN-like wake sources.
