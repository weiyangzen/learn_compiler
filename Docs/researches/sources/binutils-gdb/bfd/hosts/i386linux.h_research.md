# Research: sources/binutils-gdb/bfd/hosts/i386linux.h

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/hosts/i386linux.h`
- Purpose: Linux/i386 traditional core-file tolerance knob.
- Important symbols/configuration: `TRAD_CORE_EXTRA_SIZE_ALLOWED 4096`.
- Dependencies: none beyond consumers of the macro.
- Integration role: tells generic traditional core parsing to accept up to 4 KiB of trailing data, documented here as a dumped `task_struct`.
- Risks: intentionally loose validation can accept malformed files; the comment admits the real structure size varies.
- Study notes: this is purely policy, not parsing logic.
