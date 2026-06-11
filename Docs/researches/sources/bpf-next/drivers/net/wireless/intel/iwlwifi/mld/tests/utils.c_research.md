# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/utils.c

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/utils.c`
- Purpose: shared KUnit scaffolding to instantiate minimal `iwl_mld`, vif/link/STA/chanctx objects, synthetic packets, and common channel definitions.
- Important symbols: `iwlmld_kunit_test_init()`, `iwlmld_kunit_add_vif()/add_link()/add_chanctx()`, association helpers, `iwlmld_kunit_setup_sta()`, `iwlmld_kunit_assoc_emlsr()`, `iwlmld_kunit_get_phy_of_link()`.
- Dependencies/integration: directly uses production allocation helpers like `iwl_construct_mld()`, FW ID allocators, and driver private layout assumptions for vif/sta/link objects.
- Risks: intentionally does not model full opmode state; some comments note missing pieces (`hw->priv`, TXQ init, HE/EHT revisit). Tests built on it should not be mistaken for full-stack behavior.
- Study notes: best place to understand minimal invariants the production code expects from vif/link/sta structures in unit tests.
