# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-tls.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-tls.s`
Purpose: negative relocation-usage coverage for TLS-related suffixes. Important items: invalid `@gottpoff`, `@tlsld`, `@tlsgd`, `@tlsdesc`, `@tlscall` placements, bad base registers, wrong instruction types, and illegal destination sizes. Integration role: relocation semantic checks for x86-64 TLS fixups. Risks/study notes: important because errors come from relocation context rules, not normal instruction decoding.
