# Research: sources/binutils-gdb/sim/testsuite/d10v/t-mod-ld-pre.s

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/d10v/t-mod-ld-pre.s`
Large modulo-addressing test: toggles modulo mode in `PSW`, programs `MOD_E`/`MOD_S`, and checks wraparound behavior for `ld` and `ld2W` with increment/decrement, then reruns with modulo disabled. Study note: this is one of the more architecture-semantic-heavy D10V tests.
