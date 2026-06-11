# Research: sources/binutils-gdb/gdb/syscalls/mips-o32-linux.xml.in

Source group: `group-000362-f685b737a6ae`
Grouped report: `Docs/researches/groups/group-000362-f685b737a6ae_research.md`

## `sources/binutils-gdb/gdb/syscalls/mips-o32-linux.xml.in`
Raw MIPS o32 syscall-number source. It contains the same long historical inventory as the generated file but no `groups`, so it is best read as the ABI ledger from which enriched metadata is built. Dependencies are the kernel o32 syscall table and the shared DTD. Integration role is to isolate architecture numbering from cross-architecture classification policy. Study note: because o32 mixes legacy interfaces (`syscall`, `stty`, `gtty`, `socketcall`) with modern additions, this file is a useful reference for spotting which behaviors are ABI artifacts versus Linux-wide syscall evolution; risk remains that manual edits here can silently diverge from both kernel tables and group defaults if regeneration is skipped.
