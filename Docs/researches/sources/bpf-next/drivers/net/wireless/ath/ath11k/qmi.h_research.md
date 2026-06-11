# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/qmi.h

Source group: `group-002735-2d5f2504f567`
Grouped report: `Docs/researches/groups/group-002735-2d5f2504f567_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/qmi.h`
- Purpose: QMI protocol/header definitions for ath11k, including message IDs, size limits, enums, request/response structs, driver-side state, and public service-control APIs.
- Important symbols: service IDs/instance IDs, timeouts, memory region types, BDF types, event enum `ath11k_qmi_event_type`, `struct ath11k_qmi` state container, and all QMI request/response C structs mirrored by `qmi.c` element-info tables.
- Dependencies: Linux QMI core, mutex/spinlock/workqueue primitives, and CE/core data structures.
- Integration role: this is the internal protocol contract between ath11k and Qualcomm firmware; `qmi.c` serializes/deserializes exactly these layouts.
- Risks/study notes: header values are effectively wire ABI. The fixed array limits (`MAX_NUM_MEM_SEG`, `MAX_NUM_CE`, `MAX_DATA_SIZE`) constrain what `qmi.c` can encode. `ATH11K_HOST_VERSION_STRING` is currently `"WIN"`, which is notable because it is sent in WLAN config.
