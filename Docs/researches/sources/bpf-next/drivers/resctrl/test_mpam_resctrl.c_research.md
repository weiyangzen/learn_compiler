# Research: sources/bpf-next/drivers/resctrl/test_mpam_resctrl.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/resctrl/test_mpam_resctrl.c`
Purpose: KUnit coverage for MPAM `mbw_max`/percentage conversion logic that is included into `mpam_resctrl.c`, not built as a standalone unit.

Important symbols/configuration: `percent_value_cases[]` encodes spec-derived fixed-point reference vectors; `__prepare_percent_value_test()` synthesizes `mpam_props` with `mpam_feat_mbw_max`; tests cover `mba_class_use_mbw_max()`, `get_mba_granularity()`, `percent_to_mbw_max()`, `mbw_max_to_percent()`, and round-trip stability across `bwa_wd` widths 1..16.

Dependencies/integration: Depends on driver internals such as `struct mpam_props`, feature setters, and MBA helpers; parameterized with `KUNIT_ARRAY_PARAM` and a custom width generator for exhaustive width testing.

Risks/study notes: Assumes the driver uses round-to-nearest semantics and warns when low-width behavior deviates. Good reference for intended numerical boundaries: width validation, saturation at 1% granularity, exactness at 0/100%, and stability expectations when converting between coarse and fine representations.
