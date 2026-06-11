# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/hcmd.c

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/hcmd.c`
- Purpose: sanity checks for host-command metadata tables used by the MLD code.
- Important symbols: `test_hcmd_names_sorted()` and `test_hcmd_names_for_rx()`.
- Dependencies/integration: depends on exported `iwl_mld_groups`, `global_iwl_mld_goups_size`, `iwl_mld_rx_handlers`, and generic `iwl_get_cmd_string()` lookup.
- Risks: typo-like global name `global_iwl_mld_goups_size` comes from production code/API and the test matches it; test only validates ordering and lookup presence, not semantic correctness.
- Study notes: lightweight guard against stale command tables causing “UNKNOWN” RX handler names.
