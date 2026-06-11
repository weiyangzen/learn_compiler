# Research: sources/binutils-gdb/gdb/gdb_bfd.h

Source group: `group-000308-9a83e6627b30`
Grouped report: `Docs/researches/groups/group-000308-9a83e6627b30_research.md`

## `sources/binutils-gdb/gdb/gdb_bfd.h`
- Purpose: public interface for GDB’s BFD wrapper subsystem.
- Important symbols/configuration: `TARGET_SYSROOT_PREFIX`, refcount API (`gdb_bfd_ref`, `gdb_bfd_unref`), `gdb_bfd_ref_ptr`, open helpers, section mapping/CRC helpers, iovec abstraction `gdb_bfd_iovec_base`, section-range adapters, stat/mtime wrappers, and cached symtab API.
- Dependencies: GDB registry, byte-vector, function-view, ref_ptr, iterator helpers, and BFD types.
- Integration role: standardizes how other GDB code should open/cache/map/query BFDs and discourages direct raw BFD usage for cached operations like symtab canonicalization.
- Risks: some APIs transfer subtle ownership and filename normalization rules, especially `gdb_bfd_open` with `target:` prefixes and `gdb_bfd_mark_parent`/`gdb_bfd_record_inclusion`.
- Study notes: this header captures the intended “safe BFD usage” contract inside GDB.
