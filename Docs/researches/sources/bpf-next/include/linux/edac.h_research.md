# Research: sources/bpf-next/include/linux/edac.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/edac.h`
Large EDAC core API header covering memory-controller topology, DIMM/rank/csrow descriptors, error classification/reporting, operation state, scrub/ECS/memory-repair feature ops, and device registration. Important symbols include `struct mem_ctl_info`, `struct dimm_info`, `struct csrow_info`, `struct edac_raw_error_desc`, the many enum sets (`mem_type`, `edac_type`, `scrub_type`, `hw_event_mc_err_type`), and helpers like `edac_get_dimm()` and feature descriptor registration APIs. Dependencies are broad: device/core kernel infra, NUMA, workqueues, debugfs, and optional scrub/ECS/mem-repair configs; integration role is the common RAS framework for memory error reporting and management features across MC drivers. Risks/study notes: there is legacy csrow-based and newer DIMM/layered topology support in one API, many feature APIs are optional/config-gated, string buffers/label aggregation have fixed sizes, and several enums/bitmasks serve as user-visible capability vocabulary.
