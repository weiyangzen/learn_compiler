# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/img.h

Source group: `group-002807-25a6eda25fd6`
Grouped report: `Docs/researches/groups/group-002807-25a6eda25fd6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/img.h`
- Purpose: runtime representation of a loaded firmware image and capability set.
- Important symbols/configuration: `enum iwl_ucode_type`, `struct iwl_ucode_capabilities`, `fw_has_api()`, `fw_has_capa()`, paging constants and `struct iwl_fw_paging`, `struct iwl_fw_dbg`, and the top-level `struct iwl_fw`.
- Dependencies/integration: this is the central data model consumed everywhere in the subset: dump logic reads `fw->dbg`, command/version lookups read `fw->ucode_capa`, paging code reads `fw->img[*].paging_mem_size`, PNVM loading uses embedded `pnvm_data`, and regulatory code reads `ucode_ver`.
- Risks: several arrays and embedded structs mirror firmware ABI or device expectations; capability bitmaps must match the numeric enums in `file.h`; paging-related constants are used in allocation, DMA, and dump paths and must stay coherent.
- Study notes: if following control flow, `struct iwl_fw` is the immutable firmware description, while `struct iwl_fw_runtime` in other headers carries mutable per-device state.
