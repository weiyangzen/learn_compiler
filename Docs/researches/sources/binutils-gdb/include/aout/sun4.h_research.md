# Research: sources/binutils-gdb/include/aout/sun4.h

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/include/aout/sun4.h`
Sun4/SPARC-specific a.out extension header overriding page/layout macros and defining reverse-engineered dynamic-linking structures such as `external_sun4_dynamic` and `external_sun4_dynamic_link`. It is ABI-relevant for SunOS4-style shared libraries and PLT/GOT/dynamic tables; the main study note is that many definitions are explicitly heuristic or inferred from behavior, so portability and exactness are fragile.
