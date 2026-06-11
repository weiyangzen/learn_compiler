# Research: sources/binutils-gdb/gdb/features/s390-linux64v2.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390-linux64v2.c`
Generated `v2` hybrid target adding both `last_break` and `system_call`. It keeps split GPR halves and adds system-call metadata at the end of the Linux feature. Integration role is the richest non-vector/non-trace 31-bit-on-z/Architecture Linux layout in this subset. Risk is regnum drift if any feature ordering changes.
