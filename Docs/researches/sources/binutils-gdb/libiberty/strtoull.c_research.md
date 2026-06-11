# Research: sources/binutils-gdb/libiberty/strtoull.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/strtoull.c`
- Purpose: `unsigned long long` analogue of `strtoul`, gated by `HAVE_LONG_LONG`.
- Important symbols/config: local `ullong_type`; overflow saturates to `ULLONG_MAX` and sets `ERANGE`.
- Dependencies/integration/risks/study notes: same integration role and caveats as `strtoul`, with width controlled by configure-time support.
