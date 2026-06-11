# Research: sources/binutils-gdb/bfd/libbfd.h

Source group: `group-000140-afe64ddafadb`
Grouped report: `Docs/researches/groups/group-000140-afe64ddafadb_research.md`

## `sources/binutils-gdb/bfd/libbfd.h`
- Generated internal BFD implementation header, not public API. It centralizes private structs, default helper functions/macros, and backend hook prototypes used across archive handling, symbol/reloc processing, linking, debug lookup, memory I/O, and target dispatch.
- Important data structures/macros: `struct artdata` and `struct areltdata` for archive state; `struct bfd_in_memory` for in-memory BFDs; `struct bfd_iovec` for backend file operations; `struct orl` for archive map emission; `struct dwarf_debug_section`; section/link hash helpers; `bfd_read_p`/`bfd_write_p`; `BFD_ASSERT`; `_bfd_mul_overflow`; mmap fallbacks; `_bfd_alloc_and_read`/`_bfd_malloc_and_read`.
- Integration role: this is the glue layer behind BFD jump tables. Many macros map “missing feature” backends to generic stubs like `_bfd_nosymbols_*`, `_bfd_norelocs_*`, `_bfd_nolink_*`, or archive variants (`_bfd_archive_bsd`, `_bfd_archive_coff`, `_bfd_vms_lib`). It also exposes common link/debug helpers used by format backends such as COFF, ECOFF, ELF-derived code, and archive readers.
- Dependencies visible here: `hashtab.h`, `hidden.h`, many BFD core types (`bfd`, `asection`, `asymbol`, `bfd_link_info`, `reloc_howto_type`, `bfd_target`), plus stdio/stat/mmap-related facilities through transitive includes.
- Risks: heavy macro indirection and generated content make call paths hard to trace; many helpers assume exact ownership/lifetime rules (`bfd_alloc` vs `bfd_malloc`, archive cache, cached symbols/debug info); fallback macros can silently change behavior by target; inline read helpers guard truncation only when `rsize` is not compile-time constant.
- Study notes: treat this as the map of BFD subsystems. Follow categories rather than reading top-to-bottom: archives, symbol/debug lookup, link helpers, reloc helpers, file I/O abstraction, then backend vectors. The reloc-name table under `_BFD_MAKE_TABLE_bfd_reloc_code_real` is ABI-facing enumeration metadata for many architectures.
