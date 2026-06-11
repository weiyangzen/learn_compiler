# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/qmi.c

Source group: `group-002724-4529bb256139`
Grouped report: `Docs/researches/groups/group-002724-4529bb256139_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/qmi.c`
- Purpose: QMI control-plane implementation for ath10k SNOC platforms, handling WLAN firmware service discovery, MSA memory permission setup, board-data download, capability exchange, firmware mode/config requests, and event-driven bring-up/teardown.
- Important flows: server arrival triggers indication registration, optional host-cap request, MSA memory-region query, SCM permission assignment, MSA-ready handshake, and capability fetch. Later events handle MSA-ready and FW-ready indications via an ordered workqueue.
- Important symbols: `ath10k_qmi_map_msa_permission()` / `_unmap_...()` manage hypervisor/XPU memory access via `qcom_scm_assign_mem`; `ath10k_qmi_bdf_dnld_send_sync()` segments board data into `QMI_WLFW_MAX_DATA_SIZE_V01` chunks; `ath10k_qmi_wlan_enable()` sends config then mode.
- Data/control coupling: `ath10k_qmi_cap_send_sync_msg()` caches chip/board/soc/fw metadata into `struct ath10k_qmi` and writes firmware build ID into SMEM; `ath10k_qmi_fetch_board_file()` sets `ar->id.qmi_*` selectors before calling core board-file fetch.
- Event machinery: `ath10k_qmi_driver_event_post()` queues lightweight event objects; `ath10k_qmi_driver_event_work()` serializes handling of server arrival/exit and firmware indications outside QRTR callback context.
- Dependencies: Linux QMI/QRTR, Qualcomm SCM/SMEM, device tree properties, ath10k SNOC glue, ath10k core board-file loading, and protocol definitions from `qmi_wlfw_v01.h`.
- Risks: several platform quirks are hardcoded (`msleep(20)` after MSA info, optional 8-bit host-cap request, `no_msa_ready_indicator` behavior). Fixed-size `mem_region[MAX_NUM_MEMORY_REGIONS]` mirrors protocol limits. Error paths can leave bring-up partially complete until explicit cleanup.
- Study notes: the visible `version` parameter in `ath10k_qmi_cfg_send_sync_msg()` and `msa_size` parameter in `ath10k_qmi_init()` are unused here, which is a maintenance clue. This file is the orchestration layer; protocol encoding itself lives in `qmi_wlfw_v01.*`.
