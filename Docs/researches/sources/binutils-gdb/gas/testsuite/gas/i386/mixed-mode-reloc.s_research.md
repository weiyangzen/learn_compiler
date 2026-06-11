# Research: sources/binutils-gdb/gas/testsuite/gas/i386/mixed-mode-reloc.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/mixed-mode-reloc.s`
Purpose: relocation test across `.code16`, `.code32`, and `.code64` in one source. Important symbols/config: labels `_start16/_start32/_start64`, `xtrn@got`, `xtrn@plt`; integration role: checks mode-dependent relocation emission from mixed-mode assemblies; risks/study notes: the same logical operations are repeated per mode, making comparison straightforward.
