# Research: sources/binutils-gdb/sim/testsuite/h8300/shll.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/shll.s`
- Purpose: validates logical left shift (`shll`) for register destinations across 8/16/32-bit widths, including H8SX-only larger immediates and register-count forms.
- Important symbols/configuration: only register forms are covered here; `sim_cpu` controls availability of word/long ops and H8SX-only counts like `#4`, `#8`, `#16`, plus `reg8` shift counts.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc) macros for CCR and register assertions; serves as a concise ISA/flags sanity suite compared with `shar.s`/`shlr.s`.
- Risks: no memory-destination coverage here, so it does not validate encoder/simulator behavior for addressing modes. One encoding comment is missing `0x` (`;;; .word 1030`), which weakens disassembly cross-checking.
- Study notes: expected results show that `shll` updates `N/Z/C` based on logical shift output, not arithmetic sign rules; register-count tests also verify count-source register preservation.
