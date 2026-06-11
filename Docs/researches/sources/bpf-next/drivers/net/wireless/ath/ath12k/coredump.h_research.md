# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/coredump.h

Source group: `group-002738-15c2b21ce464`
Grouped report: `Docs/researches/groups/group-002738-15c2b21ce464_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/coredump.h`
- Purpose: coredump binary-format definitions and compile-time feature gating.
- Important symbols/config:
  - Dump version `ATH12K_FW_CRASH_DUMP_V2`.
  - `enum ath12k_fw_crash_dump_type`.
  - Packed on-wire/binary structs: `ath12k_tlv_dump_data`, `ath12k_dump_file_data`.
  - `CONFIG_ATH12K_COREDUMP` stubs for disabled builds.
- Dependencies: uses QMI memory-region enum in function declarations, `guid_t`, packed little-endian fields.
- Integration role: defines the dump file ABI emitted via `devcoredump` and consumed by collection/upload code.
- Risks:
  - Packed binary layout is ABI-sensitive; field order and sizes matter for post-processing tools.
  - Comment in `ath12k_tlv_dump_data` still references `ath11k_fw_crash_dump_type`, a naming carryover worth noting during code archaeology.
- Study notes: `ath12k_dump_file_data.data[]` is the envelope for concatenated TLVs.
