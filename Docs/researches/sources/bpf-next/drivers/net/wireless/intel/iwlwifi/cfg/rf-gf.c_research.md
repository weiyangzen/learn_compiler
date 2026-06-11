# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-gf.c

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-gf.c`
- Purpose: RF capability table and firmware declarations for GF-family AX/HE/EHT-adjacent radios.
- Important symbols/configuration: API fixed at 100, firmware prefixes for SO/TY/MA/BZ/SC variants, `iwl_rf_gf` capability struct with UHB, VHT MU-MIMO, HT params, `IWL_NVM_EXT`, `IWL_NUM_RBDS_HE`, and firmware declarations via `IWL_FW_AND_PNVM` or `MODULE_FIRMWARE`.
- Dependencies/integration: pure RF-layer config consumed by MAC-family configs elsewhere; the pnvm-aware macros indicate runtime dependence on both base firmware and per-platform NVM overlays for some devices.
- Risks/study notes: mixed use of `IWL_FW_AND_PNVM` and plain `MODULE_FIRMWARE` is notable and likely reflects differing packaging requirements across silicon families. The single RF config is reused broadly, so per-platform differences must come from MAC tables or PCI matching.
