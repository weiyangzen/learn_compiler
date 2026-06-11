# Research: sources/binutils-gdb/gdb/extract-store-integer.h

Source group: `group-000302-b150ebbeeefa`
Grouped report: `Docs/researches/groups/group-000302-b150ebbeeefa_research.md`

## `sources/binutils-gdb/gdb/extract-store-integer.h`
- Purpose: declares GDB’s byte-buffer integer marshaling helpers for target/host conversion, centered on endian-aware extraction and storage of integer values and typed addresses.
- Important symbols: `extract_integer<T>` and `store_integer<T>` are the primary templates; inline wrappers specialize common signed/unsigned `LONGEST`/`ULONGEST` cases; `extract_typed_address`, `store_typed_address`, and `copy_integer_to_size` cover pointer/address and width-adjustment paths.
- Dependencies: uses `gdb::array_view`, `gdb_byte`, `bfd_endian`, `LONGEST`, `ULONGEST`, `CORE_ADDR`, and a `RequireLongest<T>` constraint type defined elsewhere; includes `<type_traits>` for integral gating.
- Integration role: this is a low-level ABI/data-layout boundary used by higher layers that decode target memory/register bytes into host integers and write values back in target representation.
- Risks: correctness depends on exact endian, width, and sign-extension behavior in out-of-line definitions not shown here; template constraints are asymmetric (`extract_integer` uses `std::is_integral`, `store_integer` uses `RequireLongest<T>`), so accepted type sets differ.
- Study notes: treat this as foundational utility API rather than implementation; the inline overloads show the intended public calling patterns and reveal that raw pointer+length use is normalized into `array_view`.
