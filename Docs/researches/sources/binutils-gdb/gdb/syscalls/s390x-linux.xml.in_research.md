# Research: sources/binutils-gdb/gdb/syscalls/s390x-linux.xml.in

Source group: `group-000363-ba6cd1dd9955`
Grouped report: `Docs/researches/groups/group-000363-ba6cd1dd9955_research.md`

## `sources/binutils-gdb/gdb/syscalls/s390x-linux.xml.in`
Source template for s390x: raw names/numbers only, no group classification, and the `feature` doctype. Important content is the 64-bit-specific syscall inventory, which already differs from 31-bit s390 by omitting many compatibility forms and time64 wrappers. It integrates as the pre-enrichment sibling of `s390x-linux.xml`, still traceable to the same kernel syscall table comment. Study note: template/final comparison is the quickest way to see that metadata enrichment is separate from ABI selection.
