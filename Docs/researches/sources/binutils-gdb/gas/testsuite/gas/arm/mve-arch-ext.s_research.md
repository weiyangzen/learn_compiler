# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-arch-ext.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-arch-ext.s`
Minimal MVE enablement test that requires both `.arch armv8.1-m.main` and `.arch_extension mve` before accepting `asrl`. It exists to prove the feature gate path, so the key study note is that the instruction is valid only after both architecture and extension state are set.
