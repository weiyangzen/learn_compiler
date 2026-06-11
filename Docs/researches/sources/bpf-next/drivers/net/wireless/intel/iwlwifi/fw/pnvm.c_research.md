# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/pnvm.c

Source group: `group-002807-25a6eda25fd6`
Grouped report: `Docs/researches/groups/group-002807-25a6eda25fd6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/pnvm.c`
- Purpose: selects a PNVM source, parses the PNVM image/TLVs, loads PNVM and reduced-power data into the transport, then waits for firmware PNVM completion notification.
- Important symbols/configuration: source selection enum `iwl_pnvm_source`, parser helpers `iwl_pnvm_parse()` / `iwl_pnvm_handle_section()`, source fetchers `iwl_pnvm_get_from_fs()` and `iwl_get_pnvm_image()`, transport loaders `iwl_pnvm_load_pnvm_to_trans()` / `_load_reduce_power_to_trans()`, and top-level `iwl_pnvm_load()`.
- Dependencies/integration: depends on firmware TLV types from `file.h`, SKU matching, BIOS/UEFI helpers, notification-wait subsystem, and transport hooks for loading PNVM/reduced-power tables.
- Risks: PNVM parsing is stateful and tolerant of multiple container styles, including deprecated separators and embedded TLVs; one failed parse permanently flips `fail_to_parse_pnvm_image`, preventing retries; source selection is family/RF-type sensitive and can silently fall back between BIOS, external file, and embedded data.
- Study notes: the parser searches for a matching SKU block, then for matching HW type within that block, then accumulates payload chunks. The actual “apply” step is transport-owned.
