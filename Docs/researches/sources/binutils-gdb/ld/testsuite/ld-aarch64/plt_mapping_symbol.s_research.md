# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/plt_mapping_symbol.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/plt_mapping_symbol.s`
Small PLT/mapping-symbol test calling `__tls_get_addr`, then placing raw data `.xword 0xffee` in `.text`. Integration role is checking that inserted PLT code/mapping symbols do not confuse subsequent disassembly or section parsing. Study note: mixed code/data in `.text` is intentional.
