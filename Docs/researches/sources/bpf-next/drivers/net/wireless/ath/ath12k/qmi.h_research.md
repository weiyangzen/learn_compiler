# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/qmi.h

Source group: `group-002741-0b2189fef0fb`
Grouped report: `Docs/researches/groups/group-002741-0b2189fef0fb_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/qmi.h`
- Purpose: QMI protocol/header surface for ath12k, containing constants, enums, runtime state structs, protocol message structs, and small event-block helpers.
- Important symbols/config: service IDs/version/instance IDs, BDF/calibration constants, `enum ath12k_qmi_event_type`, `struct ath12k_qmi`, memory-region structs, host-cap/MLO-related structs, request/response structs for mem, cap, BDF, M3, AUX_UC, WLAN mode/config/ini, and `enum ath12k_qmi_target_mem`.
- Dependencies/integration/risk notes: depends on `linux/soc/qcom/qmi.h`; this file is both internal driver API and protocol schema declaration. It is effectively ABI-like with firmware, so field ordering, sizes, max lengths, and message IDs are the main study targets; duplicated-looking constants and placeholder structs reflect protocol framing rather than ordinary C modeling.
