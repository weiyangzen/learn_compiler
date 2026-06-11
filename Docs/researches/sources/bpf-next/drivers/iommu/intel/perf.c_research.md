# Research: sources/bpf-next/drivers/iommu/intel/perf.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/intel/perf.c`
Purpose: Lightweight latency accounting for selected DMAR operations.

Important symbols/configuration: Global `latency_lock`, `dmar_latency_enable/disable/update/snapshot()`, `struct latency_statistic`, fixed histogram buckets in nanosecond ranges, and string tables for counter/type names.

Dependencies/integration/risks/study notes: Uses `iommu->perf_statistic` storage and is gated at build time by `CONFIG_DMAR_PERF` through `perf.h`. The disable path zeros `sizeof(*lstat) * DMAR_LATENCY_NUM` from `&lstat[type]`, which looks broader than a single element and deserves review. Snapshot/reporting is text-oriented and intended for diagnostics, not hot-path analytics.
