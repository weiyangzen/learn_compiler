# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/erratum843419_tls_ie.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/erratum843419_tls_ie.s`
TLS Initial Exec version of the 843419 erratum pattern, using `adrp :gottprel:l_tlsievar` and `:gottprel_lo12:` in a far-branch section. Integration role is ensuring workaround logic handles TLS IE address sequences too. Risk/study: combines section-distance stress with TLS relocation classes.
