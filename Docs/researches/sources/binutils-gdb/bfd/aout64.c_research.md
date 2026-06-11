# Research: sources/binutils-gdb/bfd/aout64.c

Source group: `group-000084-56074428505b`
Grouped report: `Docs/researches/groups/group-000084-56074428505b_research.md`

## `sources/binutils-gdb/bfd/aout64.c`
- Purpose: 64-bit counterpart to `aout32.c`, selecting 64-bit generic a.out support.
- Important symbols/configuration: sets `ARCH_SIZE 64` before including `aoutx.h`.
- Dependencies/integration: same template-instantiation role as `aout32.c`, but for 64-bit a.out consumers.
- Risks: any ABI-sensitive differences live in `aoutx.h` and the including backend macros, so this file alone conveys almost no policy; misuse would come from assuming it has independent 64-bit logic.
- Study notes: compare with `aout32.c` to see that bitness selection is template-based rather than implemented as separate source bodies.
