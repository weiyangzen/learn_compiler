# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/rx.c

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/rx.c`
- Purpose: KUnit coverage for duplicate-frame detection logic.
- Important symbols: `is_dup_cases[]`, `setup_dup_data_state()`, `setup_rx_pkt()`, `test_is_dup()`.
- Dependencies/integration: tests production `iwl_mld_is_dup()` using synthetic headers and `iwl_rx_mpdu_desc`, with per-STA duplicate state installed through test helpers.
- Risks: assumes queue 0 and synthetic frame shapes; validates `RX_FLAG_DUP_VALIDATED` / `RX_FLAG_ALLOW_SAME_PN` outcomes but not downstream reorder interactions.
- Study notes: good reference for driver expectations around retry bit, QoS/non-QoS TID mapping, multicast bypass, and A-MSDU subframe PN reuse rules.
