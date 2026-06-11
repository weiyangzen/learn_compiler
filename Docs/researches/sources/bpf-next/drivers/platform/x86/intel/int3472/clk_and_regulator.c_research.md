# Research: sources/bpf-next/drivers/platform/x86/intel/int3472/clk_and_regulator.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/int3472/clk_and_regulator.c`
- Purpose: helper library for discrete INT3472 clock and regulator registration.
- Important symbols: `_DSM` GUID `img_clk_guid`, `skl_int3472_enable_clk()`, custom `clk_ops`, `skl_int3472_register_regulator()`.
- Dependencies/integration: ACPI DSM or GPIO-backed clock control, clk/clkdev APIs, GPIO-enabled regulators, `platform_data/x86/int3472.h`.
- Risks/study notes: regulator ops are intentionally empty except GPIO-backed enable semantics; `software_node_register_node_group()` behavior is assumed elsewhere, and frequency comes from ACPI `SSDB` buffer parsing.
