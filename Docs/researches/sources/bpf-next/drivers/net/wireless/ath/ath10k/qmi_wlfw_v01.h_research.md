# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/qmi_wlfw_v01.h

Source group: `group-002724-4529bb256139`
Grouped report: `Docs/researches/groups/group-002724-4529bb256139_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/qmi_wlfw_v01.h`
- Purpose: protocol definition header for the WLAN firmware QMI service: message IDs, enums, struct layouts, maximum sizes, and extern declarations for encoding tables.
- Important configuration/constants: service ID/version, all request/response/indication IDs, payload size caps such as `QMI_WLFW_MAX_DATA_SIZE_V01`, CE/shadow-reg/service count limits, FW status bits, and CE attribute flag values.
- Important ABI structs: CE pipe/service config structs, memory-region and memory-segment structs, capability structs, and all concrete QMI request/response/indication message layouts with corresponding `*_MAX_MSG_LEN` constants.
- Integration role: this is the wire-format contract shared by `qmi.c` and `qmi_wlfw_v01.c`; callers fill these structs and pass the matching `qmi_elem_info` metadata to the kernel QMI layer.
- Dependencies: standard integer types and Linux QMI response struct definitions.
- Risks: this header is protocol ABI, so field order, sizes, and max-length constants are critical. There is also a visible duplicate `#define QMI_WLFW_MAX_NUM_GPIO_V01 32` later in the file, which is harmless if identical but is an avoidable maintenance trap.
- Study notes: many fields use `<name>_valid` gates for optional TLVs; understanding those flag/payload pairs is essential before changing any request construction logic.
