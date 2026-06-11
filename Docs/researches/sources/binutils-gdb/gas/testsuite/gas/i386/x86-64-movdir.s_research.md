# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-movdir.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-movdir.s`
Purpose: positive coverage for `movdiri` and `movdir64b` in 64-bit mode. Important items: mixed 32/64-bit register destinations, RIP/EIP-style symbolic addressing attempts, and absolute-symbol forms in both syntaxes. Integration role: acceptance and relocation/addressing behavior for MOVDIRI/MOVDIR64B. Risks/study notes: interesting because some visible forms deliberately exercise unusual address-size spellings.
