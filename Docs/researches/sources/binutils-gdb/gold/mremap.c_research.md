# Research: sources/binutils-gdb/gold/mremap.c

Source group: `group-000438-f39f2536d2b0`
Grouped report: `Docs/researches/groups/group-000438-f39f2536d2b0_research.md`

## `sources/binutils-gdb/gold/mremap.c`
Purpose: portability shim for `gold_mremap`, used when gold needs `mremap`-like behavior on systems that may lack the syscall/API.

- Important symbols/config: `gold_mremap`, `HAVE_MMAP`, `HAVE_SYS_MMAN_H`, `MAP_ANONYMOUS` fallback to `MAP_ANON`, `MAP_FAILED`, `ENOSYS`, `ATTRIBUTE_UNUSED`.
- Behavior: with `HAVE_MMAP`, it allocates a fresh anonymous private mapping with `mmap`, copies `min(old_size, new_size)` bytes via `memcpy`, then `munmap`s the old region. Without `HAVE_MMAP`, it always fails with `errno = ENOSYS`.
- Dependencies: `config.h` drives feature detection; `ansidecl.h` supplies `ATTRIBUTE_UNUSED`; libc/mm APIs provide `mmap`, `munmap`, `memcpy`, and `errno`.
- Integration role: this is a narrow compatibility layer for gold internals, not a full `mremap` replacement.
- Risks: flags are ignored; original mapping properties are not preserved; the implementation assumes moveable remap semantics and anonymous writable memory, so it is only safe for the specific gold use case described in comments.
- Study notes: this file is intentionally tiny and policy-heavy; the key fact is that gold tolerates emulated resize-by-copy but not the full Linux `mremap` contract.
