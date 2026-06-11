# Research: sources/elfutils/libcpu/i386_disasm.c

Source group: `group-004708-830f1d6bb1f6`
Grouped report: `Docs/researches/groups/group-004708-830f1d6bb1f6_research.md`

## `sources/elfutils/libcpu/i386_disasm.c`
Purpose: table-driven x86 disassembler implementation. Important symbols/config: prefix bit enums, mnemonic string tables, AMD 3DNow handling, `struct output_data`, `i386_disasm`, generated `DISFILE` inclusion, and a mini formatting language over `%m`, `%o.N`, `%l`, `%a`. Dependencies: `libeblP.h`, `memory-access.h`, generated `i386_dis.h`, `i386_mne.h`, and helpers from `i386_data.h`. Integration role: the main x86 backend invoked through libebl/libasm disassembly APIs. Risks/study notes: very complex control flow mixes prefix recognition, table matching, formatting, symbolic comments, and dynamic buffer growth; duplicated `#include <config.h>` is harmless but noticeable; correctness depends heavily on generated tables.
