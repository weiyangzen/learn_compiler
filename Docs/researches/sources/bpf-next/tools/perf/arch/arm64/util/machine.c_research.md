# Research: sources/bpf-next/tools/perf/arch/arm64/util/machine.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm64/util/machine.c`
- Purpose: arch-specific record option tweak for arm64 callchain capture.
- Important symbols: `arch__add_leaf_frame_record_opts()`.
- Dependencies: `record_opts`, arm64 register IDs.
- Integration role: ensures LR is sampled so leaf-frame callchains can be reconstructed.
- Risks/study notes: single-bit mutation only; assumes LR is sufficient/desired extra context.
