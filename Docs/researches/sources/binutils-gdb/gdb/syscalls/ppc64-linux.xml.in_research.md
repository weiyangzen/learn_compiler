# Research: sources/binutils-gdb/gdb/syscalls/ppc64-linux.xml.in

Source group: `group-000363-ba6cd1dd9955`
Grouped report: `Docs/researches/groups/group-000363-ba6cd1dd9955_research.md`

## `sources/binutils-gdb/gdb/syscalls/ppc64-linux.xml.in`
This is the PPC64 template counterpart to the generated XML: raw syscall names/numbers, no `groups`, and the `feature` doctype. Important content is the ABI-specific inventory itself, including `newfstatat` and `semtimedop`, which shows it is not just a copy of 32-bit PPC. Its integration role is as a generation input adjacent to `ppc64-linux.xml`, with the kernel `syscall.tbl` comment as provenance. Main risk is template/final mismatch, especially because the files are visually similar until ABI-specific names are inspected.
