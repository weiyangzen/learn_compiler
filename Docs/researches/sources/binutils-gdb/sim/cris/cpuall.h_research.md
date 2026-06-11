# Research: sources/binutils-gdb/sim/cris/cpuall.h

Source group: `group-000603-7605deff2200`
Grouped report: `Docs/researches/groups/group-000603-7605deff2200_research.md`

## `sources/binutils-gdb/sim/cris/cpuall.h`
Purpose: generated aggregator for CRIS CPU-family-specific engine/CPU/decode headers, plus fallback generic `argbuf`/`scache` definitions when `WANT_CPU` is not set. Important symbols are the conditional includes for `engv*.h`/`cpuv*.h`/`decodev*.h`, external declarations of `crisv10_mach` and `crisv32_mach`, and the generic `struct argbuf`/`struct scache`. Dependencies are build-time family macros such as `WANT_CPU_CRISV10F` and `WANT_CPU_CRISV32F`. Integration role: the central family multiplexer for the CRIS simulator; risk is mainly preprocessor-configuration complexity and ODR/include-shape issues if family macros are inconsistent.
