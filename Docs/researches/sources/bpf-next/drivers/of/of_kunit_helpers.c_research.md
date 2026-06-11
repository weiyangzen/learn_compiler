# Research: sources/bpf-next/drivers/of/of_kunit_helpers.c

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/of_kunit_helpers.c`
- Purpose: KUnit resource-managed wrappers for OF operations, mainly overlay apply/remove and `of_node_put()`.
- Important symbols/config: `of_root_kunit_skip()`, `of_overlay_fdt_apply_kunit()`, `of_node_put_kunit()`, `KUNIT_DEFINE_ACTION_WRAPPER(...)`; overlay helper is gated by `CONFIG_OF_OVERLAY && CONFIG_OF_EARLY_FLATTREE`.
- Dependencies/integration: ties KUnit resource cleanup into overlay removal and node ref dropping; uses exported overlay APIs and `of_root`.
- Risks/study notes: `of_root_kunit_skip()` explicitly skips arm64/riscv ACPI cases where no DT root exists; overlay helper stores a copied overlay ID so teardown can remove even if caller scope ends.
