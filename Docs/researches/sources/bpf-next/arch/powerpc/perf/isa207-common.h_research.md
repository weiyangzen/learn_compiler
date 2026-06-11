# Research: sources/bpf-next/arch/powerpc/perf/isa207-common.h

Source group: `group-000839-38258da2f174`
Grouped report: `Docs/researches/groups/group-000839-38258da2f174_research.md`

## `sources/bpf-next/arch/powerpc/perf/isa207-common.h`
- Purpose: constants, bitfield definitions, constraint encodings, and prototypes for ISA 2.07+ PMU support.
- Important symbols/config: raw event layout macros (`EVENT_*`, `p9_*`, `p10_*`), constraint-field macros (`CNST_*`), MMCR/MMCRA bit helpers, SIER/SIER2 extraction macros, and exported helper prototypes.
- Dependencies: shared by generic and chip-specific PMU implementations like `power10-pmu.c`.
- Integration role: this is the encoding contract between user-visible raw event bits and scheduler/MMCR programming logic.
- Risks: very high leverage header; a wrong shift/mask here corrupts validation, scheduling, and register programming across architectures.
- Study notes: read alongside `isa207-common.c`; the comment blocks describing raw-event and constraint layouts are the key reference.
