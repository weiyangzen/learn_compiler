# Research: sources/bpf-next/drivers/resctrl/test_mpam_devices.c

Source group: `group-003138-880ae9e01c4a`
Grouped report: `Docs/researches/groups/group-003138-880ae9e01c4a_research.md`

## `sources/bpf-next/drivers/resctrl/test_mpam_devices.c`
- Purpose: KUnit coverage for selected MPAM device-layer helpers and feature-merging logic.
- Important symbols: `test__props_mismatch()` validates sanitization of `mpam_props`; `test_mpam_enable_merge_features()` exercises many hierarchy/feature merge scenarios using fake class/component/vMSC/RIS graphs; `test_mpam_reset_msc_bitmap()` checks bitmap reset writes for widths crossing 32-bit boundaries.
- Dependencies/config: only built when `CONFIG_MPAM_KUNIT_TEST` is enabled, and is included directly into `mpam_devices.c`, so it can reach static internals.
- Integration role: guards subtle correctness properties that are easy to break during refactors, especially feature compatibility merging and MMIO bitmap programming.
- Risks/study notes: tests are narrowly targeted rather than end-to-end. They are useful for understanding intended semantics of aliasing vs non-aliasing feature merges, which is otherwise buried in the driver logic.
