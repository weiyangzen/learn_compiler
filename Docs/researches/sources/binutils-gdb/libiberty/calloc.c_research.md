# Research: sources/binutils-gdb/libiberty/calloc.c

Source group: `group-000521-5a453b336f7a`
Grouped report: `Docs/researches/groups/group-000521-5a453b336f7a_research.md`

## `sources/binutils-gdb/libiberty/calloc.c`
- Purpose: fallback `calloc` implemented with `malloc` plus `bzero`.
- Important symbols: `calloc(size_t nelem, size_t elsize)`.
- Dependencies/configuration: depends on externally declared `malloc` and local `bzero`.
- Integration role: replacement when libc lacks `calloc`.
- Risks:
  - No overflow check on `nelem * elsize`; undersized allocation is possible on overflow.
  - Zero-size requests are normalized to `1 * 1`, which is compatible with some but not all libc behaviors.
- Study notes: very old-style portability code with explicit prototype comments for wide-pointer systems.
