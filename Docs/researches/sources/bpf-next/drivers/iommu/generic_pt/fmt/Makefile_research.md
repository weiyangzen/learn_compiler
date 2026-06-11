# Research: sources/bpf-next/drivers/iommu/generic_pt/fmt/Makefile

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/fmt/Makefile`
Purpose: build-time generator for per-format generic-PT modules and their KUnit variants. Important logic is the `create_format` macro, `iommu_pt_fmt-*` lists keyed off config symbols, and the double-compilation rule that rebuilds each format source with `-DGENERIC_PT_KUNIT=1`. Integration role: this is how one templated implementation fans out into separate objects per hardware format. Risks/study notes: KUnit coverage depends on the generated `kunit_iommu_*.o` objects, so format additions must update the `iommu_pt_fmt-*` lists or tests silently disappear.
