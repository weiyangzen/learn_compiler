# Research: sources/bpf-next/include/uapi/linux/cyclades.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/cyclades.h`
Purpose: legacy Cyclades serial-driver ioctl definitions kept only for compatibility. Important symbols: compile-time `#warning` notices, `struct cyclades_monitor`, and raw ioctl numbers `CYGETMON` through `CYGETWAIT`. Dependencies/integration: standalone legacy UAPI. Risks/study notes: the header explicitly states support has been removed, so new code should avoid depending on it; ioctl numbers remain ABI baggage rather than active feature surface.
