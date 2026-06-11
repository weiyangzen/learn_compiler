# Research: sources/binutils-gdb/ld/testsuite/ld-vxworks/tls-3.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vxworks/tls-3.s`
VxWorks TLS test with two TLS data objects `i` and `j` and two descriptors `__tls__i`/`__tls__j`. Purpose is verifying multiple TLS vars and descriptors in one input. Integration checks section merging and descriptor emission. Risk/study: `.tls_data` and `.tls_vars` are marked `"a"` here, highlighting section-flag handling.
