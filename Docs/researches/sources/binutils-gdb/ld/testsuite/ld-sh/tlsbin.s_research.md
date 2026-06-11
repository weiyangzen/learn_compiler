# Research: sources/binutils-gdb/ld/testsuite/ld-sh/tlsbin.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/tlsbin.s`
Non-PIC SH TLS executable-side test covering IE and LE access models. Important configuration is `.tbss` with globals/locals (`bg1`, `bg2`, `bl1`, `bl2`), GOT-base setup in `r12`, then sequences for `@GOTTPOFF` on shared/global/local/hidden symbols and direct `@TPOFF` on executable-defined symbols. Dependencies include TLS library symbols like `sG3`, `sh1`, `sh2`, and SH TLS ABI use of `gbr`. Risk/study: comments encode expected relaxation paths, especially IE->LE transitions.
