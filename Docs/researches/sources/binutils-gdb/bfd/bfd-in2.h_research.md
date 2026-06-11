# Research: sources/binutils-gdb/bfd/bfd-in2.h

Source group: `group-000087-c5d1a66ed880`
Grouped report: `Docs/researches/groups/group-000087-c5d1a66ed880_research.md`

## `sources/binutils-gdb/bfd/bfd-in2.h`

Generated public/internal umbrella header for BFD. It is the central contract that exposes core object-file abstractions, backend dispatch tables, endian/relocation helpers, archive/symbol/section APIs, and target architecture metadata. The header is generated from many `bfd/*.c` sources, so it is an interface aggregation layer rather than a hand-maintained implementation file.

- Purpose: define the main BFD types and APIs used by binutils/gdb components to read, write, inspect, relocate, and link many object formats through a single frontend.
- Build/configuration: requires `config.h` first; substitutes configure-time placeholders like `@supports_plugins@`, `@wordsize@`, `@bfd_default_target_size@`, `@bfd_file_ptr@`, `@bfd_ufile_ptr@`. `BFD64` is derived from host BFD word size, not necessarily target size.
- Important low-level helpers: `PTR_ADD`/`NPTR_ADD` avoid UBSAN/null-pointer arithmetic issues; `BFD_ALIGN` and `align_power` standardize address alignment; `startswith` and `bfd_plugin_enabled` are tiny inline utilities.
- Core scalar types: `bfd_vma`, `bfd_signed_vma`, `bfd_size_type`, `file_ptr`, `ufile_ptr`, `flagword`, `bfd_byte`. These form the ABI basis for addresses, offsets, sizes, and flags across all backends.
- Memory model: `bfd_alloc`, `bfd_zalloc`, `bfd_release` indicate arena-style allocation tied to a `bfd`, which many returned strings/structures rely on.
- Endianness/data access: `bfd_get_*`/`bfd_put_*` and header variants abstract byte swapping via backend methods in `bfd_target`; `bfd_get_bits`/`bfd_put_bits` provide generic width-based access.
- Hashing: `bfd_hash_entry` and `bfd_hash_table` provide reusable symbol/name tables with pluggable `newfunc`, allocation through hidden objalloc storage, traversal, rename, and replace operations.
- Section model: `asection` is a large stateful record for linker and file I/O. Important fields are names, flags, VMA/LMA, size/rawsize/compressed size, reloc vectors, alignment, file positions, contents, owner, output mapping, and many linker/backend bitfields. Section flags (`SEC_*`) encode allocation/load/debug/group/merge/TLS/relaxation/link-once semantics and are critical to linker behavior.
- Section helpers: inline accessors like `bfd_section_name`, `bfd_section_size`, `bfd_is_com_section`, `discarded_section`, and list manipulators (`bfd_section_list_*`) are foundational for nearly all section iteration/manipulation code.
- Global synthetic sections: `_bfd_std_section[4]` backs `bfd_com_section_ptr`, `bfd_und_section_ptr`, `bfd_abs_section_ptr`, `bfd_ind_section_ptr`; many symbol APIs assume these sentinel sections exist.
- Symbol model: `asymbol` carries owner BFD, name, value, `flags`, section, and backend-private payload. `BSF_*` flags classify locality, weakness, debugging, TLS, section symbols, synthetic symbols, GNU ifunc/unique, etc.
- Archive model: `carsym`, `symindex`, `bfd_openr_next_archived_file`, `bfd_set_archive_head` expose archive member traversal and symbol map handling.
- Architecture catalog: `enum bfd_architecture` and `bfd_arch_info_type` define supported CPU families/machines, compatibility checks, parsing, fill-buffer hooks, and instruction-relocation constraints. This is a major cross-target registry.
- BFD object model: `struct bfd` holds filename, target vector `xvec`, I/O hooks, cache state, format/direction/plugin/LTO flags, section list, symbol tables, architecture, archive linkage, backend private `tdata`, BFD-owned allocator, build-id, and mmap tracking. It is the top-level mutable object used everywhere in BFD.
- Error/threading/runtime services: `bfd_error_type`, `bfd_get_error`, `bfd_set_error`, error/assert handlers, `bfd_init`, and `bfd_thread_init` establish global library state and diagnostics.
- Format/link APIs: declarations cover format checking, relocation canonicalization, symbol tables, debug line lookup, linker entry points, group handling, compression, corefile inspection, debuglink following, and file opening/closing.
- Backend dispatch: `BFD_SEND` and `BFD_SEND_FMT` route operations through `bfd_target`. `bfd_target` is the backend vtable: format probes, byte-swappers, section readers, symbol/reloc/link/archive hooks, dynamic symbol APIs, endianness, flags, and backend-private data. This is the main integration seam between generic BFD code and per-format/per-architecture implementations.
- Relocation system: `arelent`, `reloc_howto_type`, `complain_overflow`, `bfd_perform_relocation`, and the huge `enum bfd_reloc_code_real` define the canonical relocation vocabulary. The enum is effectively a shared ABI between assemblers, linkers, and backend howto tables.
- Compression support: `compressed_debug_section_type`, `compression_type`, name conversion helpers for `.debug_*`/`.zdebug_*`, and section compression/decompression APIs show that DWARF compression is handled in generic BFD layers.

Risks and constraints visible here:

- This file is generated; direct edits will be overwritten and should instead be made in source generators (`bfd-in.h` and listed `.c` files).
- Many semantics depend on backend callbacks; generic callers may compile cleanly but still fail at runtime if a target does not implement a hook as expected.
- Bitfields in `struct bfd`, `asection`, and `reloc_howto_struct` are layout-sensitive and easy to misuse across ports or when debugging serialized assumptions.
- `BFD_ARCH_SIZE` is host/build-driven, so code must not assume target address size equals `bfd_vma` width.
- Section sizes may be in octets while some offsets/addresses are in target bytes; helpers like `bfd_octets_per_byte` and `bfd_get_section_limit` exist specifically to avoid unit bugs.
- The relocation enum is enormous and order-sensitive for some backends; adding/reordering values can break tables and backend mappings.
- Archive, plugin, LTO, mmap, and compression flags live in the same top-level `bfd` object, so lifecycle/state interactions are nontrivial.

Study notes:

- Treat this file as the map of BFD concepts: `bfd` object, `asection`, `asymbol`, `bfd_target`, `bfd_arch_info_type`, `reloc_howto_struct`.
- To understand behavior, follow the “Extracted from …” markers back to the named implementation files such as `section.c`, `syms.c`, `reloc.c`, `targets.c`, and `bfd.c`.
- For backend-specific execution paths, start from `BFD_SEND` call sites and then inspect the relevant `bfd_target` instance in target backend sources.
- For linker research, section flags, relocation howtos, and the `_bfd_link_*` hooks in `bfd_target` are the highest-value areas to trace first.
