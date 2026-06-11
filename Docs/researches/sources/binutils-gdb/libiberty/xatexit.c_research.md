# Research: sources/binutils-gdb/libiberty/xatexit.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/xatexit.c`
- Purpose: unlimited-registration alternative to `atexit`, paired with `xexit`.
- Important symbols/config: chunked stack of `struct xatexit` blocks, each with `XATEXIT_SIZE` function slots; global `_xexit_cleanup` hook is set on first registration.
- Dependencies/integration/risks/study notes: depends on `libiberty.h`, `malloc`, `config.h`. Integration role is centralized cleanup for libiberty clients that choose the `x*` termination path. It is not thread-safe and requires callers to use `xexit`, not plain `exit`.
