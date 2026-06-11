# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/cmdevt.c

Source group: `group-002827-05e49c8a4f3f`
Grouped report: `Docs/researches/groups/group-002827-05e49c8a4f3f_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/cmdevt.c`
- Purpose: command/event transport core between driver and firmware; manages command buffers, pending/current command state, firmware downloads, responses, timeout recovery, and some power-sleep transitions.
- Important symbols/config:
  - Command-node lifecycle: `mwifiex_init_cmd_node()`, `mwifiex_get_cmd_node()`, `mwifiex_clean_cmd_node()`, `mwifiex_insert_cmd_to_free_q()`, `mwifiex_recycle_cmd_node()`.
  - Main pipeline: `mwifiex_send_cmd()` -> `mwifiex_insert_cmd_to_pending_q()` -> `mwifiex_exec_next_cmd()` -> `mwifiex_dnld_cmd_to_fw()` -> `mwifiex_process_cmdresp()`.
  - Event/power flows: `mwifiex_process_event()`, `mwifiex_cmd_timeout_func()`, `mwifiex_check_ps_cond()`, `mwifiex_hs_activated_event()`, `mwifiex_process_hs_config()`, `mwifiex_process_sleep_confirm_resp()`.
  - Firmware-capability parsing: `mwifiex_ret_get_hw_spec()`.
- Dependencies visible here:
  - Uses interface ops callbacks (`host_to_card`, `cmdrsp_complete`, `event_complete`, `card_reset`, `device_dump`, `wakeup`, `update_mp_end_port`) supplied by lower bus layers.
  - Delegates command preparation/response handling to `mwifiex_sta_prepare_cmd()`, `mwifiex_uap_prepare_cmd()`, `mwifiex_process_sta_cmdresp()`, `mwifiex_process_sta_event()`, `mwifiex_process_uap_event()`.
- Integration role:
  - This is the execution spine underneath cfg80211, debugfs, ethtool, and power-management code.
  - `mwifiex_ret_get_hw_spec()` populates foundational adapter capability state later consumed by `cfg80211_register_cfg80211()`.
- Risks:
  - High concurrency sensitivity around `curr_cmd`, pending queues, timers, and wait-queue completion.
  - Timeout recovery is aggressive (`device_dump`, optional `card_reset`) and marks firmware bad globally.
  - `mwifiex_cancel_pending_ioctl()` explicitly notes that nulling `curr_cmd` is dangerous; this is a maintenance hotspot.
  - USB vs non-USB transport header handling diverges in multiple places.
- Study notes:
  - Best tracing path: synchronous `mwifiex_send_cmd(..., sync=true)` to see wait-queue behavior.
  - `mwifiex_ret_get_hw_spec()` is the key capability bootstrap point: band support, 11n/11ac, antenna count, region, API versions, host MLME enablement.
