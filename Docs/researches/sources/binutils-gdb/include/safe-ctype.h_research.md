# Research: sources/binutils-gdb/include/safe-ctype.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/safe-ctype.h`
- Purpose: locale-independent, signed-char-safe replacement for `<ctype.h>` macros.
- Important symbols: host-charset detection (`HOST_CHARSET_*`), bitset categories in `_sch_*`, lookup tables `_sch_istable`, `_sch_toupper`, `_sch_tolower`, uppercase-safe macros like `ISALPHA`, `ISIDST`, `TOUPPER`.
- Integration role: shared parsing infrastructure can classify bytes deterministically across locales and for all 0..255 values.
- Dependencies: requires external definitions of the lookup tables; includes `<ctype.h>` only to immediately poison standard macros.
- Risks/study notes: includers must use uppercase macros only; the deliberate redefinitions like `#define isalpha(c) do_not_use_isalpha_with_safe_ctype` will break mixed usage; charset detection only distinguishes ASCII, EBCDIC, or unknown.
