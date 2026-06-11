# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/tls-gd-3.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/tls-gd-3.s`
ELF TLS/GOT relocation test for m68k function `foo`: it builds a GOT base with `_GLOBAL_OFFSET_TABLE_@GOTPC`, then references `x@TLSGD(%a5)` and `x@GOT(%a5)`. Visible dependencies are the TLS/GOT relocation suffixes, standard frame setup, and `.comm x,4,2`. Integration role is ABI-sensitive relocation emission; study note: the prologue arithmetic `lea (-6, %pc, %a5), %a5` is part of the calling convention setup being exercised.
