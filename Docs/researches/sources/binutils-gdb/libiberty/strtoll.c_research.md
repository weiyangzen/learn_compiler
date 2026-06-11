# Research: sources/binutils-gdb/libiberty/strtoll.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/strtoll.c`
- Purpose: `long long` analogue of `strtol`, compiled only with `HAVE_LONG_LONG`.
- Important symbols/config: local typedefs `ullong_type`/`llong_type`; overflow logic mirrors `strtol`; fallback `ULLONG_MAX`/`LLONG_MAX/MIN`.
- Dependencies/integration/risks/study notes: same parser structure and same caveats as `strtol`, just widened. Availability is build-config dependent.
