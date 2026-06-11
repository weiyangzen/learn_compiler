# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/core.c

Source group: `group-002738-15c2b21ce464`
Grouped report: `Docs/researches/groups/group-002738-15c2b21ce464_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/core.c`
- Purpose: main device/core lifecycle orchestration: firmware/board data loading, suspend/resume, recovery/reset, hardware grouping/MLO coordination, workqueue/timer setup, SOC/PDEV bring-up and teardown.
- Important symbols/config:
  - Module params: `ath12k_debug_mask`, `ath12k_ftm_mode`.
  - Memory profiles: `ath12k_mem_profile_based_param[]` keyed by `enum ath12k_qmi_mem_mode`.
  - Firmware/board helpers: `ath12k_core_create_*board_name()`, `ath12k_core_firmware_request()`, `ath12k_core_fetch_bdf()`, `ath12k_core_fetch_regdb()`, `ath12k_core_parse_bd_ie_board()`.
  - Power-state path: `ath12k_core_suspend*()`, `ath12k_core_resume*()`, `ath12k_core_continue_suspend_resume()`.
  - Start path: `ath12k_core_soc_create()`, `ath12k_core_start()`, `ath12k_core_qmi_firmware_ready()`, `ath12k_core_hw_group_start()`.
  - Recovery path: `ath12k_core_pre_reconfigure_recovery()`, `ath12k_core_post_reconfigure_recovery()`, `ath12k_core_reconfigure_on_crash()`, `ath12k_core_restart()`, `ath12k_core_reset()`.
  - Grouping/MLO: `ath12k_core_hw_group_assign()`, `ath12k_core_hw_group_create()`, `ath12k_core_hw_group_set_mlo_capable()`, `ath12k_core_mlo_setup()`.
- Dependencies:
  - Broadly depends on HIF/QMI/WMI/HTC/HAL/DP/MAC/debugfs/thermal/ACPI/coredump modules.
  - DT/OF graph and SMBIOS/DMI parsing for grouping and board-variant discovery.
  - Synchronization with `core_lock`, per-group `ag->mutex`, `base_lock`, completions, and workqueues.
- Integration role:
  - This is the top-level coordinator connecting transport (`ce`, `hif`, `htc`), control (`qmi`, `wmi`), datapath (`dp`), and mac80211 registration.
  - Hardware groups aggregate one or more `ath12k_base` instances into one mac80211-visible unit and coordinate MLO and recovery sequencing.
- Risks:
  - Recovery is highly stateful; many completions, flags, and counts (`reset_count`, `fail_cont_count`, `num_started`) must stay consistent.
  - Group start/stop interleaves per-device and per-group locks; wrong ordering would deadlock.
  - Board-data parsing walks packed IE blobs with length/padding checks; malformed firmware assets fail hard.
  - Reset flow intentionally returns early while waiting for partner devices; subtle group refcount bugs would strand recovery.
- Study notes:
  - Read in phases: firmware asset selection, group assignment, boot/start sequence, then crash/recovery sequence.
  - `ath12k_core_qmi_firmware_ready()` is the main post-QMI transition into full device bring-up.
  - `ath12k_core_to_group_ref_get/put()` are central to coordinating multi-device recovery/start readiness.
