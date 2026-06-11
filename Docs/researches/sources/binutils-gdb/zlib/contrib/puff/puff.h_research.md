# Research: sources/binutils-gdb/zlib/contrib/puff/puff.h

Source group: `group-000670-b522d946470b`
Grouped report: `Docs/researches/groups/group-000670-b522d946470b_research.md`

## `sources/binutils-gdb/zlib/contrib/puff/puff.h`
- Purpose: minimal public interface for the standalone `puff()` inflater.
- Important symbols: `NIL` sentinel for “size scan only” mode; `int puff(unsigned char *dest, unsigned long *destlen, const unsigned char *source, unsigned long *sourcelen)`.
- Dependencies/config: no includes besides whatever the includer needs for standard integer widths; intentionally tiny header.
- Integration role: shared by `puff.c` and `pufftest.c`; keeps the example decoupled from the broader zlib headers.
- Risks/study notes: parameter comments still describe pointer semantics in old zlib style; callers must understand that `dest == NIL` switches modes and that lengths are in/out parameters.
