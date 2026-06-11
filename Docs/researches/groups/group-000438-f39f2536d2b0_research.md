## `sources/binutils-gdb/gold/mremap.c`
Purpose: portability shim for `gold_mremap`, used when gold needs `mremap`-like behavior on systems that may lack the syscall/API.

- Important symbols/config: `gold_mremap`, `HAVE_MMAP`, `HAVE_SYS_MMAN_H`, `MAP_ANONYMOUS` fallback to `MAP_ANON`, `MAP_FAILED`, `ENOSYS`, `ATTRIBUTE_UNUSED`.
- Behavior: with `HAVE_MMAP`, it allocates a fresh anonymous private mapping with `mmap`, copies `min(old_size, new_size)` bytes via `memcpy`, then `munmap`s the old region. Without `HAVE_MMAP`, it always fails with `errno = ENOSYS`.
- Dependencies: `config.h` drives feature detection; `ansidecl.h` supplies `ATTRIBUTE_UNUSED`; libc/mm APIs provide `mmap`, `munmap`, `memcpy`, and `errno`.
- Integration role: this is a narrow compatibility layer for gold internals, not a full `mremap` replacement.
- Risks: flags are ignored; original mapping properties are not preserved; the implementation assumes moveable remap semantics and anonymous writable memory, so it is only safe for the specific gold use case described in comments.
- Study notes: this file is intentionally tiny and policy-heavy; the key fact is that gold tolerates emulated resize-by-copy but not the full Linux `mremap` contract.

## `sources/binutils-gdb/gold/object.cc`
Purpose: main implementation of gold’s ELF object ingestion pipeline: section/header reads, symbol-table reads, special-section detection, layout decisions, local symbol finalization, compressed debug handling, deferred/plugin layout, and object registration.

- Important symbols/config: `Read_symbols_data::~Read_symbols_data`, `Xindex`, `Object::read_section_data`, `Object::find_shdr`, `Sized_relobj_file<size,big_endian>::base_read_symbols`, `do_layout`, `do_layout_deferred_sections`, `do_add_symbols`, `compute_final_local_value_internal`, `build_compressed_section_map`, `Input_objects`, `make_elf_object`, `is_elf_object`. Template parameters `size` and `big_endian` are the core ABI split.
- Dependencies: heavy use of `elfcpp` readers/writers and ELF constants; linker subsystems via `Layout`, `Symbol_table`, `Output_section`, `Incremental_inputs`, `Plugin_manager`, `Cref`, DWARF/gdb-index helpers, merge/comdat machinery, and target selection via `select_target`.
- Integration role: this is the center of regular-object handling. The visible flow is `is_elf_object` -> `make_elf_object` -> `setup`/`read_symbols` -> `layout` -> `add_symbols`, with later relocation and local-symbol output support. `Input_objects` also wires objects into global linker state, duplicate-SONAME suppression, and cref/symbol-count reporting.
- Special handling visible here:
  - Extended section indexes via `SHT_SYMTAB_SHNDX` in `Xindex`.
  - `.gnu.warning.*`, split-stack notes, `.note.GNU-stack`, `.note.gnu.property`, `.eh_frame`, `.debug_*`/`.zdebug_*`, COMDAT groups, GNU linkonce sections, and GCC LTO marker sections.
  - Two-pass layout for `--gc-sections`, ICF, and plugin-deferred section placement.
  - Compressed debug sections are optionally decompressed early when later passes are likely to need them.
  - Local symbol values are finalized against output sections, including folded sections, merged sections, TLS, IFUNC, and relocatable-output cases.
- Risks:
  - This code is stateful and pass-sensitive; `do_layout` has distinct first-pass/second-pass/deferred paths and uses sentinel `Output_section*` values (`1` and `2`) to mark intermediate states.
  - Many error paths diagnose malformed ELF metadata but continue where possible, so later phases may observe partially populated state.
  - `compute_final_local_value_internal` has many special cases around discarded, folded, merged, and relaxed sections; relocation correctness depends on those distinctions.
  - Comdat/linkonce mapping for discarded sections is heuristic in some cases and explicitly size-matched.
- Study notes:
  - Read `base_read_symbols` and `do_layout` first; together they explain most of gold’s per-object lifecycle.
  - The compressed-section path and `.eh_frame`/`.gdb_index` handling show how gold avoids reading full local symbol data unless later work requires it.
  - Template instantiations at the end are the ABI surface: only configured size/endian combinations are compiled.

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

## `sources/binutils-gdb/gold/options.cc`
Purpose: command-line option registration, parsing, normalization, and semantic validation for gold, including input grouping/library semantics and plugin/sysroot/library-path setup.

- Important symbols/config:
  - Option registry state in `namespace options`: `ready_to_register`, `registered_options`, `long_options`, `short_options`.
  - Parsing helpers: `parse_long_option`, `parse_short_option`, `parse_bool`, `parse_uint`, `parse_choices`, etc.
  - High-level entry points: `Command_line::process`, `General_options::finalize`.
  - Behavioral handlers: `parse_help`, `parse_version`, `parse_library`, `parse_plugin`, `parse_R`, `parse_section_start`, `parse_push_state`, `parse_pop_state`, group/lib delimiters, and many mode setters.
- Dependencies: `options.h` declarations/macros, scripts via `script.h`, target enumeration via `target-select.h`, plugins via `plugin.h`, demangling via `libiberty`, filesystem/sysroot helpers via `filenames.h`, `stat`, and build-time config macros like `ENABLE_THREADS`, `ENABLE_PLUGINS`, `TARGET_SYSTEM_ROOT`, `LIB_PATH`.
- Integration role:
  - Option objects self-register during static construction; `Command_line` uses the registry to parse argv and build `Input_arguments`.
  - `General_options::finalize` converts raw flags/strings into normalized enums and rejects incompatible linker modes before the main link pipeline runs.
  - `Input_arguments` manages plain files plus GNU ld-style `--start-group/--end-group` and `--start-lib/--end-lib`.
- Behavior highlights:
  - Supports mixed long/short/`-z` option syntax, optional arguments, and script-driven options like `--dynamic-list` and `--version-script`.
  - Normalizes derived behaviors such as strip mode ordering, `-shared`/`-pie`/`-static` incompatibilities, demangling defaults, thread-count propagation, `-M` => `-Map -`, and sysroot-adjusted library paths.
  - Incremental-link mode gets extensive policy checks and can silently disable unsupported optimizations like GC/ICF/compressed-debug output with warnings.
- Risks:
  - Registration relies on static initialization order discipline managed by `ready_to_register`; the pattern is intentional but subtle.
  - Parsing is permissive in GNU-compatible places (`-R` meaning rpath-or-just-symbols, one- vs two-dash aliases) and fatal elsewhere, so small syntax differences can change semantics sharply.
  - `finalize` is policy-dense; later code assumes its invariants, especially around incremental mode, plugins, threading, and path normalization.
- Study notes:
  - Read `Command_line::process_one_option`, then `parse_long_option`/`parse_short_option`, then `General_options::finalize`.
  - This file is the authoritative place for gold’s user-visible option compatibility matrix among the provided sources.
