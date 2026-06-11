# Research: sources/binutils-gdb/sim/iq2000/cpuall.h

Source group: `group-000618-c66c546423f2`
Grouped report: `Docs/researches/groups/group-000618-c66c546423f2_research.md`

## `sources/binutils-gdb/sim/iq2000/cpuall.h`
- Purpose: umbrella header selecting generated CPU/decode/engine headers for requested IQ2000 CPU variants.
- Key symbols/config: conditional includes for `WANT_CPU_IQ2000BF` and `WANT_CPU_IQ10BF`; fallback definitions of `struct argbuf` and `struct scache` when `WANT_CPU` is not set; declares `extern const SIM_MACH iq2000_mach`.
- Dependencies/integration: provides a common inclusion point across simulator code regardless of whether a concrete CPU family is being compiled.
- Risks/study notes: `IQ10BF` support is referenced here but not visible elsewhere in the provided subset, so only `IQ2000BF` is substantiated by the visible code.
