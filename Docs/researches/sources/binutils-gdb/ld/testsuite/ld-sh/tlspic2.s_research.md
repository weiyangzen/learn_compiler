# Research: sources/binutils-gdb/ld/testsuite/ld-sh/tlspic2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/tlspic2.s`
Support file defining hidden TLS `.tbss` symbols `sH1` and `sH2`. Purpose is to provide hidden-but-not-local TLS symbols for `tlspic1.s` external-resolution cases. Integration is purely symbolic/visibility-based. Study note: absence of code is intentional; visibility and storage class are the test surface.
