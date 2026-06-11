# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/ser.c

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/ser.c`
- Purpose: implements SER (system error recovery) for `rtw89` as an event-driven recovery state machine with L1 and L2 reset paths.
- Important symbols: `enum ser_evt`, `enum ser_state`, `ser_state_run()`, `ser_state_goto()`, `rtw89_ser_notify()`, `rtw89_ser_recfg_done()`, `rtw89_ser_init()/deinit()`. State handlers are `ser_idle_st_hdl`, `ser_l1_reset_pre_st_hdl`, `ser_reset_trx_st_hdl`, `ser_do_hci_st_hdl`, `ser_l2_reset_st_hdl`.
- Core-dump path: `RTW89_DEF_SER_CD_TYPE` defines packed dump records for reserved PLE data and FW backtrace; `rtw89_ser_cd_prep()/send()/free()` and `rtw89_ser_fw_backtrace_dump()` build and emit a devcoredump payload.
- Dependencies: HCI reset/recovery hooks, MAC error-status setters, CAM and station cleanup, firmware/general-packet cleanup, workqueues/delayed work, devcoredump framework.
- Integration role: consumes firmware/MAC error codes in `rtw89_ser_notify()`, serializes recovery events through a private message queue, coordinates driver/HAL quiesce-resume, and restarts hardware on L2 reset.
- Risks: recovery correctness depends on matching firmware error sequencing (`M0`/`M1`/`M3`/`M5`), alarm timeout handling, and careful ordering of queue stop, DMA stop, HCI reset, and vif/CAM teardown. `SER_EV_L0_RESET` is recognized but not handled by state handlers here.
- Study notes: the state machine is explicit and compact; L1 tries a lighter DMA/HCI recovery, while L2 captures diagnostics, clears MAC binding state, stops core state, and forces `ieee80211_restart_hw()`.
