# Research: sources/binutils-gdb/ld/testsuite/ld-sh/tlspic1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/tlspic1.s`
Primary SH PIC TLS test source. It defines executable TLS globals/locals/hidden vars and then exercises GD, GD->IE, GD against local and hidden symbols, GD against hidden-but-not-local external symbols (`sH1`, `sH2`), LD with local/hidden/external-hidden vars, and IE `@GOTTPOFF` accesses. Dependencies are `__tls_get_addr@PLT`, `_GLOBAL_OFFSET_TABLE_`, and companion objects exporting `sH*`. Risk/study: this is the most complete map of SH TLS model interactions in the subset.
