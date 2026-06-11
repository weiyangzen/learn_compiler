# Research: sources/binutils-gdb/gold/dwp.cc

Source group: `group-000432-50e17de3a70a`
Grouped report: `Docs/researches/groups/group-000432-50e17de3a70a_research.md`

## `sources/binutils-gdb/gold/dwp.cc`
Purpose: standalone `dwp` utility that reads `.dwo` inputs or existing `.dwp` packages and emits a merged DWARF package file; it also supports `--verify-only` against `.debug_cu_index`.

Important symbols/configuration:
- `Dwo_file` owns input ELF handling, section discovery, string-table remapping, unit-index parsing, and verification.
- `Sized_relobj_dwo<size, big_endian>` is a minimal `Sized_relobj` adapter so `dwp` can reuse libgold ELF/object access without full linker behavior.
- `Dwp_output_file` owns target metadata, output section accumulation, `.debug_str.dwo` pooling, CU/TU indexes, ELF header/section-header emission.
- `Dwp_output_file::Dwp_index` implements the DWARF package hash/index tables with open addressing and grow-on-2/3-full behavior.
- `Dwo_name_info_reader` and `Unit_reader` are `Dwarf_info_reader` specializations for extracting `DW_AT_GNU_dwo_name` / `DW_AT_GNU_dwo_id` and building `Unit_set`s.
- CLI options: `--exec`, `--output`, `--verbose`, `--verify-only`, `--version`.

Dependencies:
- Internal gold/libgold infrastructure: `object.h`, `fileread.h`, `dirsearch.h`, `stringpool.h`, `dwarf_reader.h`, `compressed_output.h`.
- ELF/DWARF decoding via `elfcpp.h`, `elfcpp_file.h`, `dwarf.h`.
- GNU tooling glue: `getopt.h`, `libiberty.h`, `bfdver.h`.

Integration role:
- Bridges executable DWARF references, raw `.dwo` files, and prior `.dwp` files into a single package format compatible with the DWARF package file spec.
- Reuses gold’s file/ELF abstractions but is operationally a separate utility, not normal link-time code.

Risks:
- Heavy manual ownership: copied section buffers and `Unit_set` objects are heap-allocated and passed around without RAII.
- Index serialization/parsing writes/reads many fields as 32-bit values even though offsets/sizes are tracked with wider typedefs.
- `record_target_info` has a `TODO`; subsequent mixed-target inputs are effectively not validated.
- `.debug_str_offsets.dwo` remapping assumes a flat 4-byte table and valid string offset map ordering.

Study notes:
- Read `main` first, then `Dwo_file::read`, then `Dwp_output_file::finalize`.
- The key data flow is: scan sections -> merge `.debug_str.dwo` -> copy shared sections -> parse CUs/TUs -> append contributions -> write package indexes and ELF container.
