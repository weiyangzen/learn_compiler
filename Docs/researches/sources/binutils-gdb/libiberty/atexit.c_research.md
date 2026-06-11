# Research: sources/binutils-gdb/libiberty/atexit.c

Source group: `group-000521-5a453b336f7a`
Grouped report: `Docs/researches/groups/group-000521-5a453b336f7a_research.md`

## `sources/binutils-gdb/libiberty/atexit.c`
- Purpose: fallback `atexit` implemented through `on_exit` on hosts that lack `atexit`.
- Important symbols: `atexit(void (*f)(void))`, gated by `#ifdef HAVE_ON_EXIT`.
- Dependencies/configuration: depends on generated `config.h` and system `on_exit`.
- Integration role: compatibility shim selected only on platforms with `on_exit` and without usable native `atexit`.
- Risks:
  - Cast/ABI assumptions are implicit: `on_exit` normally expects a different callback signature.
  - File emits nothing unless `HAVE_ON_EXIT` is set.
- Study notes: intentionally tiny, but portability hinges on legacy libc behavior.
