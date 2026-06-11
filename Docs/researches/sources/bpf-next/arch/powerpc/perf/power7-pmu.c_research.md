# Research: sources/bpf-next/arch/powerpc/perf/power7-pmu.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/perf/power7-pmu.c`
Purpose: POWER7 PMU driver that decodes 20-bit raw events, computes constraints/MMCR programming, exposes sysfs `events`/`format`, and registers for POWER7/POWER7+.
Key symbols/config: `PM_*` and `MMCR1_*` bitfield macros, inclusion-generated event enum, `power7_get_constraint()`, `power7_get_alternatives()`, `power7_marked_instr_event()`, `power7_compute_mmcr()`, `power7_pmu`.
Dependencies/integration: uses `power7-events-list.h` as the single event source, exports generic and cache event tables to perf, and sets `PPMU_SIAR_VALID` only for `PVR_POWER7p`.
Risks/study notes: alternatives are limited but important for schedulability; only PMC1-4 get programmed through MMCR1, L2 events must share `L2SEL`, and marked-instruction logic is encoded as heuristic switches on `psel/unit`.
