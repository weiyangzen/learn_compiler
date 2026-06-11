# Research: sources/bpf-next/arch/parisc/math-emu/fpu.h

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/math-emu/fpu.h`
- Purpose: defines FPU capability/version flags and constants needed by the emulation/dispatch code to distinguish PA83/PA89/PA2.0 and Timex/Rolex extensions.
- Key symbols/deps: `PA83_FPU_FLAG`, `PA89_FPU_FLAG`, `PA2_0_FPU_FLAG`, `TIMEX_EXTEN_FLAG`, `ROLEX_EXTEN_FLAG`, `EM_FPU_TYPE_OFFSET`, `EMULATION_VERSION`, plus `ROLEX_POTENTIAL_KEY_FLAGS` and `TIMEX_POTENTIAL_KEY_FLAGS`.
- Integration/risks/study notes: `float.h` includes this in a stripped-down mode and `fpudispatch.c` uses the flags to decode instruction variants and compare-queue behavior; several macros reference external PA-RISC platform definitions not shown here, so this header is configuration glue rather than standalone logic.
