# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/file.h

Source group: `group-002807-25a6eda25fd6`
Grouped report: `Docs/researches/groups/group-002807-25a6eda25fd6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/file.h`
- Purpose: core firmware-file ABI header for ucode image layout, TLV types, capability/API bit definitions, debug TLVs, and assorted firmware-side structs.
- Important symbols/configuration: legacy headers (`iwl_ucode_header`), TLV header/types (`iwl_ucode_tlv`, `enum iwl_ucode_tlv_type`), capability/API enums (`iwl_ucode_tlv_api`, `iwl_ucode_tlv_capa`), debug TLVs (`iwl_fw_dbg_*` structs), command-version tables, firmware debug trigger/config TLVs, and helper macros like `iwl_tlv_array_len()`.
- Dependencies/integration: foundational header for `img.h/img.c`, debug dump handling, PNVM parsing, regulatory feature gating, and firmware configuration startup.
- Risks: this is effectively ABI contract space; enum values, packed struct layouts, and bit positions must remain stable; capability sets span multiple 32-bit words and are consumed through bitmaps, so misnumbering a capability would silently alter behavior.
- Study notes: for this subset, the most relevant parts are command-version tables, debug TLVs, PNVM-related TLVs, and capability bits used by `dbg.c`, `pnvm.c`, and `regulatory.c`.
