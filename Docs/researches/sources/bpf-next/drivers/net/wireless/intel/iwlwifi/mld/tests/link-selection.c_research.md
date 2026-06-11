# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/link-selection.c

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/link-selection.c`
- Purpose: KUnit coverage for link grading and EMLSR link-pair admissibility logic.
- Important symbols: `link_grading_cases[]`, `test_link_grading()`, `link_pair_cases[]`, `test_iwl_mld_link_pair_allows_emlsr()`.
- Dependencies/integration: drives production functions `iwl_mld_get_link_grade()` and `iwl_mld_emlsr_pair_state()` with synthetic MLO associations, channel contexts, beacon IEs, and PHY channel-load values.
- Risks: fixtures cover only selected bandwidth/load/same-band cases; they do not validate runtime interaction with scan/statistics-driven link changes.
- Study notes: very helpful for understanding which inputs matter to link selection: signal, QBSS channel util, per-PHY channel load, bandwidth ratio, low-latency state, and same-band constraints.
