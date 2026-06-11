# Research: sources/bpf-next/arch/sparc/math-emu/sfp-util_64.h

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/math-emu/sfp-util_64.h`
SPARC64 soft-fp machine layer. It implements `add_ssaaaa`/`sub_ddmmss` with 64-bit carry handling, `umul_ppmm` using `mulx`, a C `udiv_qrnnd` that requires normalization (`UDIV_NEEDS_NORMALIZATION 1`), and the same `abort()`/byte-order definitions as the 32-bit header.

Integration is identical to the 32-bit utility layer but tuned for 64-bit word size. Study note: the divide helper is C rather than asm, so performance/correctness tradeoffs differ from the 32-bit version.
