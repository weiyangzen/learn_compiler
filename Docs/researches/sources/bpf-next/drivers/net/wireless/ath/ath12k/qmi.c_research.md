# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/qmi.c

Source group: `group-002741-0b2189fef0fb`
Grouped report: `Docs/researches/groups/group-002741-0b2189fef0fb_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/qmi.c`
- Purpose: implements the Qualcomm QMI control plane used during firmware bring-up: capability exchange, indication registration, target memory allocation/assignment, BDF/regdb/calibration download, M3/AUX ucode delivery, firmware mode/config/ini sequencing, and async event processing from the QRTR service.
- Important symbols/config: large `qmi_elem_info` tables define message schemas; runtime logic centers on `ath12k_qmi_host_cap_send()`, `_phy_cap_send()`, `_respond_fw_mem_request()`, `_request_target_cap()`, `_load_bdf_qmi()`, `_wlanfw_m3_info_send()`, `_wlanfw_aux_uc_info_send()`, `_wlanfw_wlan_cfg_send()`, `_wlanfw_mode_send()`, and `ath12k_qmi_driver_event_work()`. MLO-specific host-cap assembly and shared-memory handling are notable.
- Dependencies/integration/risk notes: depends on Linux QMI/QRTR, firmware loading, DMA APIs, reserved memory/DT, ACPI/SMBIOS hooks, and ath12k hw-group/MLO state. Risks are high: event ordering across server-arrive/mem-ready/fw-ready, large memory allocation fallback (`target_mem_delayed`), shared MLO chunk lifetime across devices, mixed fixed-memory vs coherent-DMA paths, and many protocol fields whose correctness is schema-sensitive; study the event-worker switch as the control-plane state machine.
