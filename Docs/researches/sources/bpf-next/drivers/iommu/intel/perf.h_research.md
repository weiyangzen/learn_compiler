# Research: sources/bpf-next/drivers/iommu/intel/perf.h

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/intel/perf.h`
Purpose: Build-time interface for DMAR latency accounting.

Important symbols/configuration: `enum latency_type`, `enum latency_count`, `struct latency_statistic`, and stubbed no-op inline APIs when `CONFIG_DMAR_PERF` is off.

Dependencies/integration/risks/study notes: Shared contract between latency producers and debug/reporting consumers. The enum names and bucket semantics are part of the user-visible snapshot format, so changes affect tooling expectations. Minimal risk here; main value is understanding the conditional compilation boundary.
