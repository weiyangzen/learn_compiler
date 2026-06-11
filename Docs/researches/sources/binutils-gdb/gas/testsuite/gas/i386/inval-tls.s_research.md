# Research: sources/binutils-gdb/gas/testsuite/gas/i386/inval-tls.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/inval-tls.s`
Purpose: large negative TLS relocation testcase for i386, covering illegal use sites for `@tlsgd`, `@tlsldm`, `@tlsdesc`, `@indntpoff`, `@gotntpoff`, `@gottpoff`, and `@tlscall`. Important symbols/config: grouped comments by relocation class, many bad addressing/register combinations; integration role: validates backend relocation constraints beyond mere syntax acceptance; risks/study notes: this file is relocation-semantics heavy, so each group comment is effectively part of the specification.
