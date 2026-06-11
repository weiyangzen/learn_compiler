# Research: sources/binutils-gdb/gas/testsuite/gas/i386/nops-8.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/nops-8.s`
Purpose: raw-byte generator for all `0F 18`..`0F 1F` ModRM combinations and some prefixes using `.irp`. Important symbols/config: nested `.irp` loops over opcode/prefix/mod/reg/rm; integration role: likely disassembler or nop-recognition corpus; risks/study notes: because bytes are emitted directly, parser behavior is irrelevant.
