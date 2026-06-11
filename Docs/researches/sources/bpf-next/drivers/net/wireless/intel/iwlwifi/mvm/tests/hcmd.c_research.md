# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/tests/hcmd.c

Source group: `group-002820-34dfcf73dfb2`
Grouped report: `Docs/researches/groups/group-002820-34dfcf73dfb2_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/tests/hcmd.c`
- Purpose: KUnit regression check for host-command name table ordering.
- Important symbols: `test_hcmd_names_sorted()` iterates `iwl_mvm_groups`/`iwl_mvm_groups_size` and asserts each `iwl_hcmd_arr.arr` is sorted by `cmd_id`; `kunit_test_suite(hcmd_names)` registers the suite.
- Dependencies: relies on `../mvm.h` exporting `iwl_mvm_groups` metadata, and on `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")` for symbol namespace access.
- Integration role: protects table ordering invariants that likely matter for lookup helpers or debug name resolution elsewhere in MVM.
- Risks: it only checks monotonic order, not completeness, uniqueness, or correctness of names. If arrays are sparse or duplicated but sorted, the test still passes.
- Study notes: this is a maintenance test for metadata, not runtime radio behavior.
