# Research: sources/binutils-gdb/gas/testsuite/gas/arm/depr-swp.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/depr-swp.s`
Purpose: deprecated `swp` handling across architectures. Important symbols/config: `.arch armv4`, `.arch armv6`, `.arch armv7-a`, all using `swp`. Dependencies: deprecation warning/acceptance policy by architecture. Integration role: ensures `swp` remains parseable where intended despite deprecation. Risks/study: outcome likely warning-based in harness.
