# Research: sources/bpf-next/include/media/mipi-csi2.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/mipi-csi2.h`
Purpose: canonical MIPI CSI-2 data-type constants for short and long packets. It exposes generator-style macros for generic and user-defined packet types.  
Dependencies/integration: shared by drivers parsing or generating CSI-2 streams. Risk/study note: macro arguments are only comment-ranged, not validated.
