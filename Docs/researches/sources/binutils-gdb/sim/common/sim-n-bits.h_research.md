# Research: sources/binutils-gdb/sim/common/sim-n-bits.h

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-n-bits.h`
- Purpose: template header that generates N-bit bit-manipulation helpers via macro substitution.
- Important symbols: `LSMASKEDn`, `MSMASKEDn`, `LSEXTRACTEDn`, `MSEXTRACTEDn`, `LSINSERTEDn`, `MSINSERTEDn`, `ROTn`/`ROTLn`/`ROTRn`, `LSSEXTn`, `MSSEXTn`.
- Dependencies: requires `#define N`; uses `symcat.h`, `INLINE_SIM_BITS`, and mask macros like `LSMASKN`/`MSMASKN` defined elsewhere.
- Integration role: code-generation substrate for width-specific helpers (16/32/64, etc.) used by decoder/core logic.
- Risks: signed-shift semantics and macro-generated names make behavior/compiler assumptions important; requires careful include discipline with `N`.
- Study notes: read as a template, not a normal header; the `TAGS` comments indicate expected generated symbol families.
