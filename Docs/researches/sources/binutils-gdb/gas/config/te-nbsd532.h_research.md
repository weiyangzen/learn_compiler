# Research: sources/binutils-gdb/gas/config/te-nbsd532.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/te-nbsd532.h`
NetBSD/ns32k a.out environment: hardwires `TARGET_FORMAT "a.out-ns32k-netbsd"`, includes `obj-format.h`, and defines `NS32532` and `NS32381`. Its role is more architecture-specific than most `te-*` headers because it fixes both object format and ISA-related feature macros. Risk is that these macros may collide with other ns32k consumers, as the comment notes.
