# Research: sources/binutils-gdb/libiberty/strtod.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/strtod.c`
- Purpose: weak fallback `strtod` built on `atof`, mainly to provide `endptr` advancement.
- Important symbols/config: manually recognizes whitespace/sign, `INF`/`INFINITY`, `NAN`/`NAN(...)`, decimal digits, optional single dot, and optional `e`/`E` exponent.
- Dependencies/integration/risks/study notes: depends on `safe-ctype.h` and `atof`; comment explicitly warns it is lightly tested. It is not a full ISO C parser: no hex floats, no locale handling, minimal validation, and the signature uses `char *str` rather than `const char *`.
