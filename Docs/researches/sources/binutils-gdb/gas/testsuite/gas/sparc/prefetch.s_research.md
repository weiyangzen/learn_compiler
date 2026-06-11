# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/prefetch.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/prefetch.s`
Purpose: positive coverage for `prefetch` and `prefetcha`. Important symbols/config: legal prefetch-function values `0..31` and symbolic hints `#n_reads`, `#one_read`, etc., plus ASI-tagged forms. Dependencies/integration: parser must accept both numeric and symbolic function selectors and ASI syntax. Risks/study notes: symbolic hint mapping is the interesting part.
