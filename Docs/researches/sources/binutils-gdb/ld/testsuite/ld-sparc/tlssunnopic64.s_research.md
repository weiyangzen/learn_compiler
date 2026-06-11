# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunnopic64.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunnopic64.s`
64-bit version of the non-PIC Solaris-style TLS test. It differs mainly in GOT construction and `ldx` loads. Integration is the same IE/LE handling under 64-bit non-PIC linkage. Study note: this is a good minimal reference for `%tie_*` and `%tle_*` without GD/LD noise.
