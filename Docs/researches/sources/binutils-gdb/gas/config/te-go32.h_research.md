# Research: sources/binutils-gdb/gas/config/te-go32.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/te-go32.h`
GO32/DJGPP-style environment: `TE_GO32`, local labels, `USE_ALIGN_PTWO`, `COFF_LONG_SECTION_NAMES`, and `obj-format.h`. Important behavior is that `.align` is interpreted as a power-of-two exponent rather than byte count. Risk is semantic surprise in assembly source compatibility.
