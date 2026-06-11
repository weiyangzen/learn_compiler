# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-6-o32b.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-6-o32b.s`
o32 mixed object: `f1` does a non-PIC call to `f3`; `f2` uses `.cpload` and `%call16/%got` accesses to external funcs/data; local data also points at external objects. Role is o32 PIC/non-PIC relocation stress. Risk: GOT vs GOT_DISP differences from n32/n64.
