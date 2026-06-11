# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/tlsg32.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlsg32.s`
Tiny SPARC TLS relocation-in-debug-like-section test for 32-bit mode. It defines TLS object `a` in `.tbss`, then emits `%r_tls_dtpoff32(a)` into `.debug_foobar`. Integration checks linker handling of TLS relocations in non-loadable sections. Risk/study: this is about relocation rewriting, not runtime TLS access.
