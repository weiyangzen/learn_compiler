# Research: sources/bpf-next/arch/x86/events/amd/iommu.c

Source group: `group-000907-9eb5afb9dc6d`
Grouped report: `Docs/researches/groups/group-000907-9eb5afb9dc6d_research.md`

## `sources/bpf-next/arch/x86/events/amd/iommu.c`
- Purpose: exposes each AMD IOMMU performance counter block as a separate perf PMU with system-wide counting only.
- Important symbols:
  - `struct perf_amd_iommu`: PMU wrapper around `struct amd_iommu`, including counter-bank allocation bitmap and a spinlock.
  - `GET_*` / `GET_*_MASK` macros: decode perf `config`/`config1` fields into csource, devid, domid, pasid selectors plus masks.
  - `get_next_avail_iommu_bnk_cntr()` / `clear_avail_iommu_bnk_cntr()`: manual bank/counter allocator over `cntr_assign_mask`.
  - `perf_iommu_enable_event()`: programs source and match registers through `amd_iommu_pc_set_reg()`.
  - `amd_iommu_pc_init()`: global init; verifies IOMMU PC support, builds sysfs event list, registers one PMU per IOMMU.
- Configuration/interface:
  - Sysfs `format` exposes `csource`, `devid`, `domid`, `pasid`, and their masks.
  - Sysfs `events` are populated from `amd_iommu_v2_event_descs[]`; each maps an event name to a `csource=0x..` string.
  - PMU rejects sampling and per-task mode; `event->cpu` must be a concrete CPU.
- Dependencies/integration:
  - Depends on the AMD IOMMU subsystem (`amd_iommu_pc_supported`, `amd_iommu_pc_get_max_*`, `get_amd_iommu`, register accessors).
  - Integrates with perf via a static `pmu` template and per-device `perf_pmu_register()`.
- Risks/quirks:
  - Counter allocation is global per IOMMU PMU and not per-CPU; misuse of the bitmap math would alias counters. The shift formula `bank + (bank*3) + cntr` effectively assumes four counters per bank.
  - `perf_iommu_read()` accumulates raw 48-bit counter contents into `event->count` without subtracting a prior sample; because counting mode always starts from zero, reads after stop are expected, but repeated reads while running would over-accumulate.
  - `cpumask` sysfs is informational only here; the PMU is shared and pinned to CPU 0 by initialization.
- Study notes:
  - Read event encoding first, then `perf_iommu_enable_event()` to see how `config/config1` become hardware match registers.
  - Compare add/start/stop/read flow with other non-sampling PMUs; this file is a relatively simple counting-only backend.
