# Research: sources/bpf-next/drivers/dma/idxd/perfmon.c

Source group: `group-001264-c46a76dfbe29`
Grouped report: `Docs/researches/groups/group-001264-c46a76dfbe29_research.md`

## `sources/bpf-next/drivers/dma/idxd/perfmon.c`
Purpose: exposes IDXD hardware performance counters as a Linux perf PMU, including event/filter sysfs format, counter allocation, programming, reads, and overflow handling.

Important symbols/configuration:
- `DEFINE_PERFMON_FORMAT_ATTR(...)` instances define perf userspace encoding: `config` carries event category/event ID, `config1` carries filter fields.
- `perfmon_pmu_event_init/add/start/stop/del/read` form the PMU callback surface.
- `perfmon_validate_group()` simulates scheduling against a fake `idxd_pmu` to reject oversubscribed event groups.
- `perfmon_counter_overflow()` services `OVFSTATUS_REG()` and updates `event->count`.
- `perfmon_pmu_init()` validates `PERFCAP_REG()` capabilities before calling `perf_pmu_register()`.

Dependencies:
- Direct MMIO register programming via macros from `perfmon.h`/`registers.h`: `CNTRCFG_REG`, `CNTRDATA_REG`, `FLTCFG_REG`, `PERFRST_REG`, `OVFSTATUS_REG`, `PERFFRZ_REG`.
- Linux perf core types: `struct pmu`, `struct perf_event`, `hw_perf_event`, group iteration macros.
- Device type distinctions via `idxd->data->type` to name PMUs `dsa%d` or `iax%d`.

Integration role:
- Provides observability for IDXD/IAA hardware through standard perf tooling.
- Tied into interrupt path indirectly: `irq.c` calls `perfmon_counter_overflow()` when the perf overflow interrupt fires.

Risks:
- `skip_filter()` mutates the global `perfmon_format_attrs` array in place; if multiple devices with different filter support coexist, sysfs format exposure is global rather than per-device.
- `perfmon_assign_event()` scans `IDXD_PMU_EVENT_MAX`, while collection uses `n_counters`; mismatch safety depends on hidden struct sizing/constants.
- Counter/filter programming assumes only supported filters are written, but unsupported nonzero filter bits from userspace are silently ignored rather than rejected.

Study notes:
- Separate capability discovery (`perfmon_pmu_init`) from per-event programming (`perfmon_pmu_event_start`).
- The fake-PMU validation path is a good example of avoiding side effects while using the same scheduling logic.
