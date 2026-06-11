# Research: sources/binutils-gdb/gas/testsuite/gas/epiphany/allinsn.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/epiphany/allinsn.s`
Purpose: exhaustive positive Epiphany instruction corpus covering branch, jump/call, load/store, postmodify/index/displacement addressing, conditional moves, special-register moves, integer/FP ALU, traps, and a few regression cases (`negative displacement`, `bitr`). Symbols/config: sentinel data/text symbols `foodata` and `footext`, many `.global` labels named `*16` vs non-`16` to force 16-bit and wider encodings, plus repeated `.text` switches. Dependencies/integration: drives the gas Epiphany parser, operand checker, relocation emitter, and encoding/relaxation chooser. Risks/study: labels are test anchors rather than real routines; mixed code/data branch targets and boundary immediates are the important coverage points.
