# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/testmode.c

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/testmode.c`
- Purpose: nl80211 testmode entrypoint for ath12k. It parses vendor/testmode netlink attributes, forwards raw or FTM-segmented WMI commands to firmware, and turns firmware testmode/WMI events back into cfg80211 testmode events.
- Important symbols/config: `ath12k_tm_policy` defines accepted attrs; `ATH12K_FTM_SEGHDR_CURRENT_SEQ` and `ATH12K_FTM_SEGHDR_TOTAL_SEGMENTS` decode firmware segment headers; command dispatch happens in `ath12k_tm_cmd()` for `ATH_TM_CMD_WMI`, `ATH_TM_CMD_TESTMODE_START`, `ATH_TM_CMD_GET_VERSION`, and `ATH_TM_CMD_WMI_FTM`.
- Dependencies: cfg80211 testmode skb helpers, netlink attribute parsing, WMI send path (`ath12k_wmi_alloc_skb()`, `ath12k_wmi_cmd_send()`), HW state in `ar->ah->state`, and shared `ab->ftm_event_obj` accumulation buffer.
- Integration role: bridges userspace factory/UTF tooling to ath12k firmware. `ath12k_tm_cmd_testmode_start()` switches hardware state to `ATH12K_HW_STATE_TM`, `ath12k_tm_cmd_process_ftm()` segments outbound UTF payloads, and `ath12k_tm_process_event()` reassembles segmented inbound events before emitting nl80211 replies.
- Risks: segmented receive logic resets only when `current_seq == 0` and then advances by internal `expected_seq`, but it never validates that incoming `current_seq` matches the expected value; malformed or out-of-order segments could silently corrupt the reassembly buffer. `ab->ftm_event_obj` is shared base-wide and only partially protected, so concurrent testmode traffic across radios/MLO paths looks fragile.
- Study notes: `ath12k_tm_get_ar()` currently finds the first radio in `ATH12K_HW_STATE_TM`; `ath12k_tm_cmd()` also carries a visible `TODO` for MLO radio selection, so this code is single-radio oriented even though `ath12k_base` can host multiple pdevs.
