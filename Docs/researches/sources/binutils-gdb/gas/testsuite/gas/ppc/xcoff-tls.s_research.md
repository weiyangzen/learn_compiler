# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/xcoff-tls.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/xcoff-tls.s`
Purpose: XCOFF TLS relocation and TOC entry coverage. Symbols/config: external/internal `[TL]` tdata, external `[UL]` tbss, `.tc` entries using `@m/@ld/@ie/@le`, module handle rename to `_$TLSML`. Integration role: validates XCOFF TLS models and how internal symbols relocate against the containing csect. Risks/study: strong ABI-tooling relevance; comments clearly explain expected values/targets.
