# Research: sources/bpf-next/drivers/platform/x86/intel/tpmi_power_domains.h

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/tpmi_power_domains.h`
Public header for TPMI power-domain mapping helpers, exposing CPU/core/domain translation and cpumask lookup APIs. It is a small but important cross-module contract for TPMI-aware platform code; study note is that the API surface is intentionally minimal and CPU-centric.
