# Research: sources/binutils-gdb/gas/config/te-armfbsdeabi.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/te-armfbsdeabi.h`
FreeBSD ARM EABI environment: it layers `EABI_DEFAULT EF_ARM_EABI_VER5` on top of `te-freebsd.h`. The real behavior comes from inherited FreeBSD environment choices plus this EABI tag. Risk is mostly inherited and indirect.
