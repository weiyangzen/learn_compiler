# Research: sources/bpf-next/arch/s390/kernel/perf_cpum_cf_events.c

Source group: `group-000869-2e0364a52806`
Grouped report: `Docs/researches/groups/group-000869-2e0364a52806_research.md`

## `sources/bpf-next/arch/s390/kernel/perf_cpum_cf_events.c`
Purpose: declares sysfs-visible PMU event attributes for the s390 CPU Measurement Counter Facility and selects the applicable event set at boot based on counter-facility version, crypto version, and CPU model.

- `CPUMF_EVENT_ATTR(...)` materializes named events with fixed raw IDs; families are split into generic counter versions (`cf_fvn1`, `cf_fvn3`), crypto versions (`cf_svn_12345`, `cf_svn_6`), and model-specific tables (`cf_z10` through `cf_z17`).
- The `cpumcf_*_pmu_event_attr[]` arrays are the actual `struct attribute *` lists exported in sysfs; they are `__initdata`, so selection is expected during init only.
- `merge_attr()` concatenates three null-terminated attribute arrays into a freshly allocated array with `kmalloc_objs`; `cpumf_cf_event_group()` installs the merged result into `cpumcf_pmu_events_group.attrs`.
- Runtime dependencies are `qctri()` for counter/crypto versions, `get_cpu_id()` for machine type, and `PMU_FORMAT_ATTR(event, "config:0-63")` for raw perf encoding.
- Integration role: this file is metadata glue for the counter PMU device; other PMU logic can expose one stable `events/` directory without hardcoding all model differences elsewhere.
- Risks: the big hand-maintained tables can drift from hardware specs; selection is exact-match on `cpu_id.machine`, so unknown future machines silently fall back to generic/none; merged attributes are allocated but not freed here, implying init-lifetime ownership.
