# Research: sources/binutils-gdb/include/bfdlink.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/bfdlink.h`
- Purpose and integration: core BFD linker interface header. It defines the linker’s public data model: symbol stripping/discard policies, link-hash entry/table types, the large `bfd_link_info` configuration struct, callback vtable `bfd_link_callbacks`, link-order records, and ELF version/dynamic-list helper structs. It is the contract between generic BFD link code, target backends, and the higher-level linker.
- Important symbols and risks: `bfd_link_hash_entry`/`bfd_link_hash_table` model symbol state and the undefined/common list; `bfd_link_info` carries many mutually interacting flags (`execstack` vs `noexecstack`, `optimize` vs `skip_optional`, unresolved-symbol policies, PE/ELF output knobs); `bfd_link_callbacks` is the error/reporting hook surface. Main risks are ABI-sensitive bitfields, stale `undefs` list entries until `bfd_link_repair_undef_list`, and many tri-state or backend-dependent fields whose invariants are documented only in comments.
