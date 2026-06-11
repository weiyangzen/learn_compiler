# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/qmi_wlfw_v01.c

Source group: `group-002724-4529bb256139`
Grouped report: `Docs/researches/groups/group-002724-4529bb256139_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/qmi_wlfw_v01.c`
- Purpose: defines `struct qmi_elem_info` tables used by the Linux QMI framework to encode/decode ath10k WLAN firmware QMI messages and nested structs.
- Important symbols: each exported `..._ei[]` array maps one request/response/indication struct from `qmi_wlfw_v01.h`; private helper arrays describe nested CE pipe configs, service configs, shadow-reg entries, memory regions, capability structs, and so on.
- Protocol mechanics: descriptors specify `data_type`, element size/count, array mode, TLV type, struct offset, and nested schema. Optional fields are modeled with `QMI_OPT_FLAG`; variable-length arrays pair a `QMI_DATA_LEN` entry with a `VAR_LEN_ARRAY` payload entry.
- Integration role: these tables are consumed directly by `qmi_txn_init()` and `qmi_send_request()` in `qmi.c`, so they are effectively the serializer ABI for firmware control-plane traffic.
- Dependencies: Linux QMI core and all message struct definitions/constants from `qmi_wlfw_v01.h`.
- Risks: schema drift is high-impact here. Offsets, lengths, and element types must match the message structs exactly; a mismatch silently corrupts request/response parsing. The separate `wlfw_host_cap_8bit_req_msg_v01_ei` captures a firmware-quirk path that is easy to miss.
- Study notes: this is largely declarative. When tracing a QMI flow, read the struct in `qmi_wlfw_v01.h`, then the corresponding `..._ei[]` table here, then the caller in `qmi.c`.
