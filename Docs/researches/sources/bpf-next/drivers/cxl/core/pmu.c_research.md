# Research: sources/bpf-next/drivers/cxl/core/pmu.c

Source group: `group-001253-40bdafa203ae`
Grouped report: `Docs/researches/groups/group-001253-40bdafa203ae_research.md`

## `sources/bpf-next/drivers/cxl/core/pmu.c`
- Minimal CXL PMU device registration helper. It wraps PMU register blocks in a `cxl_pmu` device and publishes it on the CXL bus.
- The only exported entry point is `devm_cxl_pmu_add()`, which fills `struct cxl_pmu` with association metadata, points `base` at `regs->pmu`, names the device `pmu_mem%d.%d`, and uses a devm unregister action.
- Integration role is narrow: callers provide the already-mapped PMU register block and association id/index; this file only handles generic device lifetime.
- Risks/study notes: the visible switch in `devm_cxl_pmu_add()` only handles `CXL_PMU_MEMDEV`, so any future `enum cxl_pmu_type` expansion needs matching naming/validation here to avoid undefined setup paths.
