# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/qmi.h

Source group: `group-002724-4529bb256139`
Grouped report: `Docs/researches/groups/group-002724-4529bb256139_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/qmi.h`
- Purpose: public ath10k-side QMI declarations and state structures.
- Important symbols: `enum ath10k_qmi_driver_event_type` defines the internal event queue vocabulary; `struct ath10k_qmi_wlan_enable_cfg` carries CE target config, service-to-pipe config, and shadow-register config into WLAN enable/config messages.
- Runtime state: `struct ath10k_qmi` stores the QMI handle/socket, ordered workqueue, pending event list, reported chip/board/soc/fw metadata, MSA memory-region list, calibration cache metadata, and DT/quirk flags like `msa_fixed_perm` and `no_msa_ready_indicator`.
- Dependencies: Linux QMI and QRTR headers plus generated protocol header `qmi_wlfw_v01.h`.
- Integration role: provides the shared type surface between SNOC-facing control logic and the rest of ath10k.
- Risks/study notes: fixed small limits such as `MAX_NUM_MEMORY_REGIONS` and `MAX_NUM_CAL_V01` are protocol-facing assumptions; `struct ath10k_qmi_wlan_enable_cfg` passes raw pointers, so ownership/lifetime must be managed by callers.
