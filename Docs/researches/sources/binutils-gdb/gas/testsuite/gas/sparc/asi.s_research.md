# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/asi.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/asi.s`
Purpose: broad positive coverage for SPARC ASI-addressed loads. Important symbols/config: many `lduwa` forms using numeric ASIs and symbolic names such as `ASI_AIUP`, `ASI_PRIMARY_NOFAULT_LITTLE`, etc. Dependencies/integration: parser must map ASI names to constants and accept both numeric and symbolic forms. Risks/study notes: mainly enumeration coverage; useful when ASI tables change.
