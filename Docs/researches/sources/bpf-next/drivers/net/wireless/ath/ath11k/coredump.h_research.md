# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/coredump.h

Source group: `group-002729-2ac2fc84fba6`
Grouped report: `Docs/researches/groups/group-002729-2ac2fc84fba6_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/coredump.h`
- Purpose: Coredump format definitions and feature-gated API declarations.
- Important symbols/config: dump format version `ATH11K_FW_CRASH_DUMP_V2`, `enum ath11k_fw_crash_dump_type`, packed TLV wrapper `ath11k_tlv_dump_data`, and packed top-level file header `ath11k_dump_file_data` with magic, IDs, GUID, timestamps, and flexible payload.
- Dependencies: Used by core/HIF/coredump code; functionality compiles away under `CONFIG_DEV_COREDUMP`.
- Integration role: Defines the binary format uploaded to the kernel coredump facility and the interfaces called from recovery code.
- Risks: These packed structs are ABI-like dump format contracts; field changes affect tooling. The stubbed no-op implementations under disabled Kconfig mean recovery still compiles but produces no dump.
- Study notes: The format is versioned and TLV-based, suggesting extensible multi-region dumps.
