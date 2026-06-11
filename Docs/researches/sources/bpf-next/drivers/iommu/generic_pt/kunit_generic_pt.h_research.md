# Research: sources/bpf-next/drivers/iommu/generic_pt/kunit_generic_pt.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/kunit_generic_pt.h`
Purpose: KUnit suite that tests the raw format API independently of higher-level map/unmap behavior. Important coverage areas are bit-ops helpers, page-size selection, table radix geometry, entry OA reconstruction, attribute round-tripping, dirty tracking, and SW-bit handling. Dependencies are the test fixture from `kunit_iommu.h`, `pt_iter.h`, and whatever `pt_*` hooks the format exports; integration role is validating format contracts across all generated backends. Study note: many checks are level-agnostic by walking every populated level with synthetic mappings, which makes this file a good guide to expected format invariants.
