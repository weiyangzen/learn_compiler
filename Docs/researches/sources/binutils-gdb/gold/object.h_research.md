# Research: sources/binutils-gdb/gold/object.h

Source group: `group-000438-f39f2536d2b0`
Grouped report: `Docs/researches/groups/group-000438-f39f2536d2b0_research.md`

## `sources/binutils-gdb/gold/object.h`
Purpose: declares gold’s object model and per-object data structures for ELF linking, including abstract interfaces, template specializations for sized objects, symbol-value bookkeeping, GOT/PLT metadata, relocation metadata, and input-object collection.

- Important symbols/config:
  - Core types: `Object`, `Relobj`, `Sized_relobj<size,big_endian>`, `Sized_relobj_file<size,big_endian>`, `Input_objects`, `Relocate_info`.
  - Data carriers: `Read_symbols_data`, `Read_relocs_data`, `Section_relocs`, `Symbol_location_info`, `Compressed_section_info`.
  - ABI helpers: `Xindex`, `Osabi`, `Merged_symbol_value<size>`, `Symbol_value<size>`, `Got_offset_list`, `Local_got_entry_key`.
- Dependencies: `elfcpp`, `elfcpp_file`, `fileread`, `target`, `archive`, plus forward declarations for layout/output/plugin/dynamic-object subsystems.
- Integration role:
  - `Object` is the abstract ELF-object interface used by higher linker stages and by `elfcpp::Elf_file`.
  - `Relobj` adds relocatable-object state: output section mapping, relocation bookkeeping, merge maps, incremental-reloc tracking, and GC-stashed symbol/reloc data.
  - `Sized_relobj` and `Sized_relobj_file` provide size/endian-specific storage and behavior, including section offsets, local symbol arrays, deferred layout records, and ELF file access.
  - `Input_objects` owns the linker-wide list of regular and dynamic objects.
- Design details worth tracking:
  - `Object::adjust_sym_shndx` lazily creates `Xindex` when a symbol uses `SHN_XINDEX`.
  - `Symbol_value<size>` is compact but overloaded: before finalization it stores input value; after finalization it stores output value or a `Merged_symbol_value` pointer for merge-section section symbols.
  - `Relobj` stores GC and incremental-link state directly, showing that object instances persist across multiple pipeline stages.
  - `Sized_relobj_file` exposes a large set of overridable hooks for targets and relocation logic while centralizing common ELF mechanics.
- Risks:
  - Ownership is manual in several places (`File_view*`, raw arrays, `Merged_symbol_value*`, relocation maps), so lifetime discipline matters.
  - Bitfields in `Symbol_value` and stateful sentinel values for symbol-table indexes encode multiple states compactly but make misuse easy.
  - Hashes for `Section_id` and `Local_got_entry_key` are intentionally non-stable/repeatable across runs.
- Study notes:
  - The best reading order is `Object` -> `Relobj` -> `Sized_relobj` -> `Sized_relobj_file`.
  - `Symbol_value` and `Merged_symbol_value` explain most later local-symbol and merge-section behavior seen in `object.cc`.
  - The header makes clear which behavior is generic and which must be supplied by target-specific relocation code.
