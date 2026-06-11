# Research: sources/binutils-gdb/bfd/hash.c

Source group: `group-000138-fc4b3fd35d25`
Grouped report: `Docs/researches/groups/group-000138-fc4b3fd35d25_research.md`

## `sources/binutils-gdb/bfd/hash.c`
- Purpose: core BFD hash-table implementation plus shared string-table support used by multiple object formats.
- Important symbols/config:
  - Hash table core: `bfd_hash_table_init_n`, `bfd_hash_table_init`, `bfd_hash_table_free`, `bfd_hash_lookup`, `bfd_hash_insert`, `bfd_hash_rename`, `bfd_hash_replace`, `bfd_hash_allocate`, `bfd_hash_newfunc`, `bfd_hash_traverse`, `bfd_hash_set_default_size`.
  - Sizing helper: `higher_prime_number`.
  - String-table support: `_bfd_stringtab_init`, `_bfd_xcoff_stringtab_init`, `_bfd_stringtab_free`, `_bfd_stringtab_add`, `_bfd_stringtab_size`, `_bfd_stringtab_emit`.
  - Private string-table types: `strtab_hash_entry`, `bfd_strtab_hash`.
- Dependencies:
  - Uses `objalloc` for fast arena allocation and `libiberty` support.
  - Emits string-table bytes via BFD I/O helpers like `bfd_put_16/32` and `bfd_write`.
- Integration role:
  - This is foundational utility code reused by linker backends and format writers.
  - The hash-table design is intentionally subclassable via `newfunc`, which is how linker/backend-specific hash entries are built.
  - The string-table helpers support formats like a.out/COFF/ELF/XCOFF.
- Risks:
  - No deletion support; tables are monotonic until freed.
  - Resizing freezes permanently on allocation failure, changing later performance characteristics rather than hard-failing.
  - Traversal temporarily sets `frozen`, so mutation assumptions during callbacks matter.
  - `_bfd_stringtab_add` can skip deduplication when `hash == false`, which changes memory/offset behavior.
- Study notes:
  - `bfd_hash_insert` is the key function for understanding allocation, chaining, and growth.
  - The class-like `newfunc` pattern is important because many backend hash tables build on it.
  - String-table emission writes length-prefixed entries only for the XCOFF debug-style variant.
