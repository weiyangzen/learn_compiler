# Research: sources/binutils-gdb/gnulib/import/flexmember.h

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/flexmember.h`
Purpose: compute safe allocation sizes for structs with flexible array members. It corrects for pre-C11 fake flexible members and alignment rounding.

Important symbols: `FLEXALIGNOF`, `FLEXSIZEOF`. `FLEXSIZEOF` uses `offsetof + alignment - 1 + n`, then rounds down to alignment.

Dependencies: `<stddef.h>`. Integration role is foundational for allocation code in modules like `fnmatch_loop.c` and `glob.c`.

Risks/study notes: overflow detection is delegated to callers by checking whether result `< n`; the macro itself does not trap. Pre-C11 `FLEXALIGNOF` is only a “safe in practice” bound, not a true language primitive.
