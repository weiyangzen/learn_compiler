# Research: sources/binutils-gdb/gas/testsuite/gas/i386/inval-seg.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/inval-seg.s`
Purpose: negative segment-register and segment-override syntax test. Important symbols/config: illegal `movl %ds,(%eax)`/reverse form, multiple nested segment prefixes in Intel syntax; integration role: ensures GAS rejects bad segment-size combinations and malformed segment-override chains; risks/study notes: parser and operand validator both matter here.
