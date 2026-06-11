# Research: sources/binutils-gdb/sim/ppc/bits.c

Source group: `group-000635-96547bab9808`
Grouped report: `Docs/researches/groups/group-000635-96547bab9808_research.md`

## `sources/binutils-gdb/sim/ppc/bits.c`
Implementation of inlineable bit-manipulation helpers declared in `bits.h`. Visible functions provide masking/extraction in PowerPC bit numbering (`MASKED32/64`, `LSMASKED64`, `EXTRACTED`, `LSEXTRACTED64`, `INSERTED`) plus rotates (`ROTL32`, `ROTL64`), with 32-bit-target special cases inside target-word-sized operations. It depends on compile-time constants like `WITH_TARGET_WORD_BITSIZE` and macros from `bits.h`, and is included conditionally via inline machinery rather than as a normal compilation unit. Risks are semantic subtlety around PPC MSB-first bit numbering and the 32-bit-target fallback paths, which can be easy to misread if you expect conventional LSB-origin bit positions.
