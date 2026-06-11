# Research: sources/bpf-next/arch/x86/kernel/cpu/resctrl/intel_aet.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/intel_aet.c`
- Purpose: adds package-scoped resctrl monitoring backed by Intel PMT Application Energy Telemetry MMIO regions.
- Important symbols: `struct pmt_event`, `struct event_group`, static XML-derived groups `energy_0x26696143` / `perf_0x26557651`, `intel_aet_get_events()`, `intel_aet_read_event()`, `intel_aet_mon_domain_setup()`.
- Dependencies/integration: consumes `intel_pmt_get_regions_by_feature()`, filters telemetry regions by feature name/GUID/MMIO size, then exposes them as resctrl events on `RDT_RESOURCE_PERF_PKG`; integrates with `rdt=` parsing through `intel_handle_aet_option()`.
- Risks/study notes: event-group definitions are effectively ABI copies of external XML; GUID/size mismatches disable regions; forced enable can shrink usable RMID count to the minimum region count.
