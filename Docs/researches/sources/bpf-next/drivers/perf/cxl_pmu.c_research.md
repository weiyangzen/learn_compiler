# Research: sources/bpf-next/drivers/perf/cxl_pmu.c

Source group: `group-002970-247df7ebefe4`
Grouped report: `Docs/researches/groups/group-002970-247df7ebefe4_research.md`

## `sources/bpf-next/drivers/perf/cxl_pmu.c`
Implements a perf PMU driver for CXL 3.x CPMU devices discovered via the CXL bus. Core work is capability discovery in `cxl_pmu_parse_caps()`, splitting fixed vs configurable counters into `struct cxl_pmu_ev_cap` lists, then exposing matching perf `events/format/cpumask` sysfs groups and programming counters through `cxl_pmu_event_*()` paths. Dependencies are the CXL core (`../cxl/*.h`), perf PMU APIs, PCI MSI lookup, and CPU hotplug for IRQ/context affinity. Integration is dynamic: probe reads MMIO-described capabilities, requests the advertised MSI vector, registers a `struct pmu`, and migrates context/IRQ on CPU hotplug. Risks/study notes: event matching is capability-driven and subtle around fixed-counter exact-match vs configurable subset-match; filter support is only partially implemented (`hdm` only); overflow math depends on `counter_width`; probe rejects CPMUs that cannot be written while frozen.
