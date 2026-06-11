# Research: sources/binutils-gdb/sim/ppc/bits.h

Source group: `group-000635-96547bab9808`
Grouped report: `Docs/researches/groups/group-000635-96547bab9808_research.md`

## `sources/binutils-gdb/sim/ppc/bits.h`
Declares and macro-defines the PPC simulator’s bit algebra model. The file documents the unusual PPC numbering convention, defines mask/bit/extract/insert/shuffle helpers for 32/64/target-word sizes, sign extension via `EXTENDED`, alignment helpers, bit blit macros, and rotate prototypes, all parameterized by `WITH_TARGET_WORD_BITSIZE` and `WITH_TARGET_WORD_MSB`. It is a central dependency for instruction decode and semantic code because it converts between instruction-field notation and host integers. Study this before reading PPC semantics: most “weird” shifts and masks elsewhere are correct only under this MSB-first convention.
