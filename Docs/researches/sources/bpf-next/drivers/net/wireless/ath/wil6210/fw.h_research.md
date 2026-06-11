# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/fw.h

Source group: `group-002769-12e6232bbbb0`
Grouped report: `Docs/researches/groups/group-002769-12e6232bbbb0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/fw.h`
- Defines the on-disk firmware/board-file ABI: record types, packed record headers, variable-length payload layouts, magic values, and file-header metadata.
- Important symbols are `WIL_FW_SIGNATURE`, `WIL_FW_FMT_VERSION`, `enum wil_fw_record_type`, and packed records for data/fill/comment/action/direct-write/verify/gateway/concurrency/board-file records.
- Comment records are overloaded by magic numbers such as `WIL_FW_CAPABILITIES_MAGIC`, `WIL_FW_CONCURRENCY_MAGIC`, and `WIL_BRD_FILE_MAGIC`, which the loader interprets as structured metadata rather than free text.
- Integration role is shared contract between firmware packaging and `fw_inc.c` parsing/loading logic.
- Risks: all payloads are little-endian and many are flexible-array records, so size validation is mandatory; changes here are effectively firmware-format ABI changes.
