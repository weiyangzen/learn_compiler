# Research: sources/binutils-gdb/gas/testsuite/gas/arc/tls-relocs1.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/tls-relocs1.s`
Purpose: TLS relocation addend and local-symbol resolution test. Important symbols/config: `.tbss` with global `a` and local `local_tls_var`, `@a@tpoff+48`, `@local_tls_var@dtpoff@.tbss`. Dependencies: TLS addend encoding and assembler-side local-TLS resolution. Integration role: ensures addends/section-qualified local relocs are emitted correctly. Risks/study: section-local resolution is the key edge.
