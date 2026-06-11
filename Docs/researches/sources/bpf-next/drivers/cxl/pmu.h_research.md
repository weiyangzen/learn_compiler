# Research: sources/bpf-next/drivers/cxl/pmu.h

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/cxl/pmu.h`
- Small interface header for CXL PMU device objects and registration.
- Important symbols: `enum cxl_pmu_type`, `struct cxl_pmu`, `CXL_PMU_REGMAP_SIZE`, and `devm_cxl_pmu_add()`.
- Integration role: lets `pci.c` instantiate PMU child devices after discovering PMU register blocks.
- Risks / study notes: only memdev-associated PMUs are modeled here; the actual register layout and perf integration are outside this subset.
