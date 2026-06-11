# Research: sources/bpf-next/arch/alpha/include/asm/wrperfmon.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/wrperfmon.h`
Purpose: constants for the `wrperfmon` PAL call across EV5/EV6/EV67 families. Key symbols: `PERFMON_CMD_*`, `EV5/EV6/EV67_PCTR_*` masks/shifts/events. Depends on PAL perfmon interface and CPU generation. Role: shared ABI/constants layer for performance-counter control code. Risks/study: comments call out an architecture-manual misprint and corrected event-mask interpretation.
