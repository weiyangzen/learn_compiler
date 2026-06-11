# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-msr_imm.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-msr_imm.s`
Purpose: positive coverage for immediate-MSR instructions. Important items: `rdmsr` and `wrmsrns` with boundary-ish immediates and extended registers including `%r24`, plus Intel syntax mirrors. Integration role: new instruction encoding acceptance with extended register numbers. Risks/study notes: a good file to see APX-style register namespace interacting with system instructions.
