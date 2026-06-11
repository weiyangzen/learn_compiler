## `sources/libabigail/src/abg-elf-based-reader.cc`
- Purpose: thin generic front-end layer for ELF-backed readers. It subclasses `elf::reader` and adds the `elf_based_reader` entry points used by higher-level readers such as DWARF/CTF front-ends.
- Important symbols: `elf_based_reader::priv` is currently empty except for `initialize()`. Public methods are mostly forwarding glue: constructor, destructor, `initialize(elf_path, debug_info_root_paths)`, `initialize(corpus_path)`, and `read_and_add_corpus_to_group`.
- Dependencies: relies on `elf::reader`, `fe_iface`, `ir::corpus_sptr`, and `ir::corpus_group`. No ELF parsing logic lives here.
- Integration role: common reusable base that standardizes reinitialization and corpus-group insertion across ELF-derived readers.
- Risks: `priv_` currently carries no state, so this file is mostly lifecycle scaffolding. `initialize(const std::string&)` hardcodes `load_all_type=false` and `linux_kernel_mode=false` when delegating to another overload, so callers inheriting this path get a specific default behavior.
- Study notes: this is a good anchor for understanding the front-end class hierarchy, but not for ABI extraction behavior itself.

## `sources/libabigail/src/abg-elf-helpers.cc`
- Purpose: central ELF utility implementation for section lookup, symbol metadata conversion, symbol versioning, architecture checks, Linux-kernel-specific helpers, DWFL setup, dynamic tag lookup, and SONAME extraction.
- Important symbols/configuration:
  - Enum/value converters: `stt_to_elf_symbol_type`, `stb_to_elf_symbol_binding`, `stv_to_elf_symbol_visibility`, `e_machine_to_string`.
  - Section helpers: `find_section*`, `find_symbol_table_section`, `find_hash_table_section_index`, `.text/.bss/.rodata/.data/.opd` finders.
  - Versioning: `get_symbol_versionning_sections`, `get_version_*_for_versym`, `get_version_for_symbol`.
  - Kernel helpers: `find_ksymtab*`, `is_linux_kernel_module`, `is_linux_kernel`, `get_crc_for_symbol`.
  - Arch/binary helpers: `architecture_is_*`, `architecture_is_big_endian`, `lookup_ppc64_elf_fn_entry_point_address`, `get_binary_load_address`, `get_architecture_word_size`, `is_executable`, `is_dso`, `maybe_adjust_et_rel_sym_addr_to_abs_addr`.
  - Dynamic/DWFL helpers: `lookup_data_tag_from_dynamic_segment`, `initialize_dwfl_callbacks`, `create_new_dwfl_handle`, `get_soname_of_elf_file`.
  - Feature macros gate architecture support: `HAVE_EM_AARCH64_MACRO`, `HAVE_EM_TILEPRO_MACRO`, `HAVE_EM_TILEGX_MACRO`, `HAVE_EM_RISCV_MACRO`.
- Dependencies: heavy use of elfutils (`libdwfl`, `gelf`, `Elf_*`, `GElf_*`) plus `abg-tools-utils.h` and `abg-ir.h` for `elf_symbol` types.
- Integration role: shared low-level substrate used by ELF readers and symbol-table readers. This file concentrates ABI/binary-format knowledge that higher layers reuse.
- Risks:
  - Several converters abort on unexpected enum values via `ABG_ASSERT_NOT_REACHED`; newer ELF constants can become hard failures instead of soft fallbacks.
  - Many helpers assume successful `gelf_*`/`elf_*` calls and dereference results with limited null checking.
  - `get_crc_for_symbol` reads raw bytes with `reinterpret_cast<uint32_t*>` and does not visibly account for target endianness.
  - `get_version_needed_for_versym` traversal logic is subtle and easy to get wrong; it mutates `verneed` inside the inner loop rather than advancing `vernaux`.
  - `get_soname_of_elf_file` has early returns before `elf_end`/`close`, so failure paths can leak resources.
- Study notes: this file is the best single map of libabigail’s ELF assumptions, especially around symbol tables, GNU versioning, PPC64 `.opd`, and Linux kernel export conventions.

## `sources/libabigail/src/abg-elf-helpers.h`
- Purpose: public declaration surface for the ELF helper layer implemented in `abg-elf-helpers.cc`.
- Important symbols/configuration:
  - `dwfl_deleter` and `dwfl_sptr` wrap elfutils `Dwfl*` with RAII semantics.
  - ABI-facing typedefs: `addr_elf_symbol_sptr_map_type`, `address_set_type`, `address_set_sptr`.
  - Declares all helper families: value conversion, section lookup, symbol versioning, architecture detection, kernel detection, DWFL helpers, dynamic tag lookup, and SONAME lookup.
  - Defines `hash_table_kind` used to classify SYSV vs GNU hash sections.
- Dependencies: includes `config.h`, elfutils headers, `gelf.h`, `abg-ir.h`. This means ELF helpers are directly coupled to IR symbol abstractions.
- Integration role: stable interface layer between ELF utility code and reader/symtab consumers.
- Risks: the header exports a large mixed-responsibility API surface; callers need to understand which helpers are pure queries versus ones that rely on ELF file type or symbol-table conventions.
- Study notes: read this first to understand helper categories, then the `.cc` file for behavior details.

## `sources/libabigail/src/abg-elf-reader.cc`
- Purpose: implements `abigail::elf::reader`, the main ELF front-end that opens binaries, locates DWARF/CTF/BTF data, lazily loads symbols, gathers ELF properties, and builds a symbol-only `corpus` when no richer debug format is interpreted.
- Important symbols/configuration:
  - `find_alt_dwarf_debug_info_link` parses `.gnu_debugaltlink`.
  - `reader::priv` owns nearly all state: `Elf*`, symbol table section cache, `dt_needed`, debug root paths, formatted debuginfo path string for elfutils, `Dwfl_Callbacks`, `dwfl_sptr`, module/dwarf handles, alternate DWARF/CTF state, `.ctf`/`.BTF` section caches.
  - Lifecycle methods: `initialize_debug_info_root_paths`, `crack_open_elf_file`, `locate_dwarf_debug_info`, `locate_alt_ctf_debug_info`, `locate_ctf_debug_info`, cleanup helpers.
  - Symbol-facing APIs: `symtab()`, `function_symbol_is_exported/undefined`, `variable_symbol_is_exported/undefined`.
  - Corpus-facing APIs: `load_dt_soname_and_needed`, `load_elf_architecture`, `load_elf_properties`, `read_corpus`.
  - File classification helpers at bottom: `elf_file_type`, `get_type_of_elf_file`, and wrapper `get_soname_of_elf_file`.
- Dependencies: elfutils/DWFL, `abg-symtab-reader.h`, suppressions (`abg-suppression-priv.h`), ELF helpers, and `abg-tools-utils.h`.
- Integration role: foundational ELF reader reused directly for symbol-only ABI loading and as the lower layer beneath richer ELF-based readers.
- Risks:
  - `basename(const_cast<char*>(elf_path.c_str()))` mutates/aliases a `std::string` buffer through `const_cast`; that is brittle and libc-dependent.
  - `load_dt_soname_and_needed()` appends to `dt_needed` without clearing it, so repeated property loads on the same initialized reader can duplicate entries.
  - `has_btf_debug_info()` only checks cached `btf_section`; `.BTF` is not discovered during construction, so the method can return false until `find_btf_section()` is called.
  - Alternate DWARF link parsing records `buildid` length but does not visibly validate it against the located file.
  - Kernel-export filtering is applied after symtab lookup, so symbol-table correctness is delegated heavily to `symtab_reader`.
- Study notes: this file is the control plane for ELF ingestion. Follow constructor -> `crack_open_elf_file` -> `locate_*` -> `read_corpus` to understand the read pipeline.

## `sources/libabigail/src/abg-fe-iface.cc`
- Purpose: implements `fe_iface`, the common base for ABI-reading front-ends. It manages corpus path, options, suppressions, current corpus/group objects, exported-vs-undefined declaration routing, and status flags.
- Important symbols/configuration:
  - `fe_iface::priv` stores `corpus_path`, `dt_soname`, `options`, suppressions, `corpus`, and `corpus_group`.
  - `options_type` currently just wraps `environment& env`.
  - Corpus helpers: `corpus()`, `corpus_group()`, `main_corpus_from_current_group()`, `current_corpus_is_main_corpus_from_current_group()`, `should_reuse_type_from_corpus_group()`.
  - Suppression helpers: `suppressions()`, `add_suppressions()`.
  - Declaration routing: `add_fn_to_exported_or_undefined_decls`, `add_var_to_exported_or_undefined_decls`.
  - Status utilities: bitwise operators for `fe_iface::status` and `status_to_diagnostic_string`.
- Dependencies: `abg-corpus.h`, `abg-fe-iface.h`, suppression machinery, IR corpus types.
- Integration role: shared state and policy layer for ELF/DWARF/CTF readers; it standardizes how front-ends build and annotate corpora.
- Risks:
  - `fe_iface::priv` constructor initializes `corpus_path(path)` and then immediately calls `initialize()`, which clears `corpus_path`; subclasses must repopulate it later.
  - `status_to_diagnostic_string()` concatenates messages without separators, so multiple flags produce merged text.
  - `should_reuse_type_from_corpus_group()` returns `corpus_group()` from a function declared as `corpus_sptr`; the intended type relationship is not visible here and is worth verifying in the class definitions.
- Study notes: this file explains front-end shared semantics more than parsing logic. It is useful for understanding corpus construction and suppression application points.

## `sources/libabigail/src/abg-hash.cc`
- Purpose: implements stable hashing utilities plus a large portion of IR-node hash functors used for type canonicalization, equality shortcuts, and reproducible output.
- Important symbols/configuration:
  - Serialization helpers for XXH64 hashes: `deserialize_hash`, `serialize_hash`.
  - Primitive hash combinators: `combine_hashes`, `hash(uint64_t, seed)`, `hash(const string&)`, `fnv_hash`.
  - IR state helpers: `get_hashing_state`, `set_hashing_state`, `is_recursive_artefact`.
  - Cycle-handling macros: `MAYBE_RETURN_EARLY_FROM_HASHING_TO_AVOID_CYCLES`, `MAYBE_FLAG_TYPE_AS_RECURSIVE`, `MAYBE_RETURN_EARLY_IF_HASH_EXISTS`.
  - Hash functors shown here cover many IR nodes: `type_base`, `decl_base`, `type_decl`, `typedef_decl`, `qualified_type_def`, pointer/reference/array/member-pointer types, enums, function/method types, class/union hierarchies, and base specs.
- Dependencies: `xxhash.h`, `abg-ir-priv.h`, `abg-ir.h`, plus the private IR helper APIs used to traverse underlying types and cache results.
- Integration role: core performance mechanism for canonicalization and type comparison. Hashes let libabigail cheaply short-circuit many structural equality cases.
- Risks:
  - `char_to_int` accepts any alphabetic character `a-z`/`A-Z`, not just `a-f`/`A-F`, so malformed hexadecimal strings can be “accepted” into invalid values.
  - `deserialize_hash` does not validate input length or characters beyond debug assertions.
  - Recursive/cycled types can yield empty hashes intentionally, which pushes work back to structural comparison and makes caching behavior subtle.
  - Many functors manipulate hashing-state transitions directly; correctness depends on the surrounding `set_or_get_cached_hash_value` discipline from private IR code.
- Study notes: the interesting part is not the hash algorithm choice alone, but the cycle protocol. Hashing state is used as a graph-traversal guard to keep recursive IR types tractable.

## `sources/libabigail/src/abg-ini.cc`
- Purpose: implements a custom INI parser/writer plus a small parser for function-call expressions. It defines the config object model, property/value hierarchy, and stream-based parsing machinery.
- Important symbols/configuration:
  - Lexing helpers: `char_is_delimiter`, `char_is_property_value_char`, `char_is_section_name_char`, `char_is_property_name_char`, `char_is_function_name_char`, `char_is_function_argument_char`, `trim_white_space`.
  - Data model: `property`, `property_value`, `string_property_value`, `list_property_value`, `tuple_property_value`, `simple_property`, `list_property`, `tuple_property`, `config::section`, `config`.
  - Parser engine: `read_context` with buffered `peek/get/put_back`, escape handling, whitespace/comment skipping, and readers for names, values, properties, sections, and function calls.
  - Public APIs: `read_sections`, `read_config`, `write_sections`, `write_config`, `read_function_call_expr`.
- Dependencies: standard streams/strings plus `abg-fwd.h`, `abg-internal.h`, `abg-ini.h`.
- Integration role: configuration ingestion/serialization infrastructure for libabigail-style INI files; also reused for structured expression parsing.
- Risks:
  - Empty sections are dropped: `read_section()` returns nil unless at least one property is parsed.
  - `read_property()` treats missing `=` as a valid empty-valued `simple_property`, so syntax is permissive.
  - `read_function_call_expr()` returns `true` if argument parsing fails inside the loop, which can report success without a valid completed expression.
  - Escape handling is nonstandard: `\0`, `\a`, `\b`, `\r` become spaces, not literal control characters.
  - Cached string representations in `tuple_property_value` are not invalidated when callers mutate `get_value_items()` through the non-const accessor.
- Study notes: `read_context` is the key abstraction. The parser is hand-rolled and tolerant, so behavior is driven by these small character-class predicates more than by a formal grammar.

## `sources/libabigail/src/abg-internal.h`
- Purpose: internal visibility-control header for exported vs hidden symbols.
- Important symbols/configuration:
  - `ABG_HIDDEN`, `ABG_EXPORTED`.
  - `ABG_BEGIN_EXPORT_DECLARATIONS`, `ABG_END_EXPORT_DECLARATIONS` use GCC visibility pragmas when `HAS_GCC_VISIBILITY_ATTRIBUTE` is defined.
- Dependencies: `config.h` provides the feature-test macro.
- Integration role: wraps public API includes throughout the codebase so libabigail can hide internal implementation symbols at ELF link level.
- Risks: behavior is entirely build-config dependent; when the visibility attribute is unavailable, all macros collapse to no-ops.
- Study notes: small file, but important for ABI surface control and for understanding why public headers are bracketed by export pragmas elsewhere in this subset.

## `sources/libabigail/src/abg-ir-priv.h`
- Purpose: major private IR infrastructure header. It exposes internal types, caches, hashing/canonicalization helpers, ordering functors, and private storage for core IR objects.
- Important symbols/configuration:
  - Comparison/canonicalization primitives: `comparison_result`, `real_type`, `parse_real_type`.
  - Private object state: `translation_unit::priv`, `type_or_decl_base::priv`, `type_base::priv`, `environment::priv`, `class_or_union::priv`, `function_type::priv`.
  - Hash/canonicalization helpers: `do_hash_value`, `set_or_get_cached_hash_value`, `sort_types_for_hash_computing_and_c14n`, `canonicalize_types`, `hash_and_canonicalize_types`, `sort_and_canonicalize_types`.
  - Ordering utilities: `decl_topo_comp`, `type_topo_comp`, `sort_for_hash_functor`.
  - Performance-oriented internals:
    - “poor man’s RTTI” in `type_or_decl_base::priv` via `kind_`, `rtti_`, and cached base-subobject pointers.
    - Raw-address comparison caches in `environment::priv`.
    - Canonical-type indexing and naked canonical-type pointers in `type_base::priv`.
    - Multiple debug-only code paths guarded by `WITH_DEBUG_SELF_COMPARISON` and `WITH_DEBUG_TYPE_CANONICALIZATION`.
- Dependencies: `abg-hash.h`, `abg-corpus.h`, `abg-tools-utils.h`, and broad IR types from surrounding headers.
- Integration role: this is the hidden machinery behind IR equality, hashing, canonicalization, topo ordering, and debug validation. Many performance-sensitive behaviors are defined here rather than in the public IR interfaces.
- Risks:
  - Heavy reliance on mutable internal state and raw-pointer identity makes the machinery nontrivial to reason about and likely not thread-safe.
  - Comparison caches are keyed by object addresses, so correctness depends on object lifetime and immobility.
  - Push/pop stacks in `environment::priv` for composite-type comparisons require strict symmetry; early exits would be hazardous.
  - `set_hash_value` only accepts some hashing states, so subtle state bugs can silently prevent caching.
- Study notes: if you need to understand why type comparison is fast, start here. The main themes are canonicalization, cached hashes, topo sorting for deterministic processing, and replacing expensive RTTI with manual tagging.
