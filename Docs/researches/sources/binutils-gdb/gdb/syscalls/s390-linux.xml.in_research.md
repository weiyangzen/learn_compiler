# Research: sources/binutils-gdb/gdb/syscalls/s390-linux.xml.in

Source group: `group-000363-ba6cd1dd9955`
Grouped report: `Docs/researches/groups/group-000363-ba6cd1dd9955_research.md`

## `sources/binutils-gdb/gdb/syscalls/s390-linux.xml.in`
Template form of the s390 syscall table: same ABI inventory, no `groups`, and `feature` doctype. Important study points are the preserved `*32`, `time64`, and s390-specific syscall names, which show the template carries ABI complexity even before enrichment. Its role is generation input adjacent to the final `s390-linux.xml`, with provenance documented as the kernel `syscall.tbl`. Main risk is silent drift from the grouped output because semantic classification lives only in the generated sibling.
