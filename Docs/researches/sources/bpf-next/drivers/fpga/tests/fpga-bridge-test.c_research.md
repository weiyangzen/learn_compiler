# Research: sources/bpf-next/drivers/fpga/tests/fpga-bridge-test.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fpga/tests/fpga-bridge-test.c`
- Purpose: KUnit coverage for FPGA bridge core APIs: registration, exclusive `fpga_bridge_get()`, enable/disable ops, and list helpers.
- Important symbols: `bridge_stats` tracks only `enable`; `bridge_ctx` stores test-owned `device`/`fpga_bridge`; `fake_bridge_ops.enable_set = op_enable_set`; `register_test_bridge()` centralizes setup and cleanup via `kunit_add_action_or_reset()`.
- Dependencies/integration: exercises `<linux/fpga/fpga-bridge.h>` against KUnit device helpers; uses list APIs indirectly through `fpga_bridge_get_to_list()` and `fpga_bridges_*()`.
- Risks: tests only the success path and a single fake op; no negative-path coverage for registration failure, list ordering edge cases, or bridge op failures. `fpga_bridge_test_get()` assumes the second `get` returns `-EBUSY`, so it is tightly coupled to core exclusivity semantics.
- Study notes: useful as a minimal contract for bridge ownership and list lifecycle. The fake bridge stores stats in `bridge->priv`, which mirrors how real drivers hang bridge state off the core object.
