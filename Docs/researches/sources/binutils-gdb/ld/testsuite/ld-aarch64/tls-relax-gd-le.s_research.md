# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-gd-le.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-gd-le.s`
TLSGD-to-LE relaxation candidate with local `var` in `.tdata`. It should allow stronger relaxation than the IE case. Study note: local definition is the critical difference from `tls-relax-gd-ie.s`.
