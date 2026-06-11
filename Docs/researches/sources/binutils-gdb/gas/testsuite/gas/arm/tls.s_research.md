# Research: sources/binutils-gdb/gas/testsuite/gas/arm/tls.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/tls.s`
ARM and Thumb TLS relocation suite covering `.tlsdescseq`, `tlscall`, `tlsgd`, `tlsldm`, `gottpoff`, `tpoff`, and `tlsdesc`, plus a PR 18481 section testing `tpoff` arithmetic around `tbase` in `.tdata`. This is assembler+relocation coverage for TLS ABIs and interworking, with pool expressions carefully anchored to local labels.
