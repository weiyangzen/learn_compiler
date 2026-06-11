# Research: sources/bpf-next/arch/powerpc/perf/hv-gpci.c

Source group: `group-000839-38258da2f174`
Grouped report: `Docs/researches/groups/group-000839-38258da2f174_research.md`

## `sources/bpf-next/arch/powerpc/perf/hv-gpci.c`
- Purpose: implements the `hv_gpci` perf PMU on top of `H_GET_PERF_COUNTER_INFO`, plus sysfs accessors for several raw hypervisor “system information” tables.
- Important symbols/config: perf attr bitfields encode `request`, `starting_index`, `secondary_index`, `counter_info_version`, `length`, `offset`; `interface_attrs[]` is partially populated dynamically for Power10+ sysinfo files.
- Dependencies: relies on req-gen output from `hv-gpci.h`, `hv_perf_caps_get()`, per-CPU request buffer `hv_gpci_reqb`, and raw hcall return semantics (`H_PARAMETER`, `H_AUTHORITY`).
- Integration role: registers the PMU, selects event lists based on hypervisor-reported `counter_info_version_out`, and exposes both perf counters and diagnostic sysfs dumps.
- Risks: sysinfo readers manually parse opaque returned byte arrays and pagination state from partially returned buffers; several show functions duplicate continuation logic and are easy to get wrong; one hotplug state name string contains `hv_gcpi` typo in the label only.
- Study notes: separate the simple counter path (`single_gpci_request()` / `h_gpci_event_init()`) from the much more ad hoc sysinfo dump path (`processor_*_show`, `affinity_domain_*_show`).
