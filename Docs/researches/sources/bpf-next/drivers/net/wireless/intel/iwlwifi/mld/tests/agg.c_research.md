# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/agg.c

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/agg.c`
- Purpose: table-driven KUnit coverage for reorder-buffer behavior in aggregation/RX reordering code.
- Important symbols: `reorder_buffer_cases[]`, stubs `fake_iwl_mld_pass_packet_to_mac80211()` / `fake_iwl_mld_fw_sta_id_mask()`, setup helpers for MPDU descriptors, SKBs, BA data, and `test_reorder_buffer()`.
- Dependencies/integration: exercises `iwl_mld_reorder()` via synthetic `iwl_mld_baid_data`, fake STA/VIF/test harness helpers from `utils.c`, and static stubs to observe packet release order.
- Risks: tests assume one RX queue and one BA window size; they verify ordering, storage count, and head SN, but not timing/pathological concurrency.
- Study notes: useful executable spec for how old SN, duplicate, A-MSDU, wraparound, and gap-filling cases are expected to behave.
