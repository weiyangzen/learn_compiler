# Research: sources/bpf-next/include/linux/vermagic.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/vermagic.h`
Purpose: build-time module vermagic string composition. Important symbols: `MODULE_VERMAGIC_*`, `MODULE_RANDSTRUCT`, `VERMAGIC_STRING`, include-time guard `INCLUDE_VERMAGIC`. Dependencies: generated `utsrelease.h` and arch vermagic. Integration role: ensures loadable modules embed a compatibility signature matching kernel config/version/arch features. Risks: header intentionally errors if included from the wrong context; string content changes with config flags and randstruct seed, affecting module load compatibility. Study notes: this is pure build/config ABI, not runtime logic.
