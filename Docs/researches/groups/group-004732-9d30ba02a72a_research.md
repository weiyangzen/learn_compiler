## `sources/libabigail/include/abg-diff-utils.h`
- Purpose: header-only core diff engine implementing Myers O(ND) edit-graph algorithm, including middle-snake search, SES/LCS computation, and edit-script representation.
- Important symbols:
  - `point`, `snake`: edit-graph primitives with forward/reverse traversal state.
  - `d_path_vec`: diagonal-indexed storage for furthest-reaching D-path endpoints; supports negative logical indices via `offset()`.
  - `insertion`, `deletion`, `edit_script`: SES data model.
  - `default_eq_functor`, `deep_ptr_eq_functor`: pluggable equality.
  - Templated algorithms: `end_of_fr_d_path_in_k`, `end_of_frr_d_path_in_k_plus_delta`, `compute_middle_snake`, `ses_len`, `compute_diff`.
- Dependencies: STL containers/streams/exceptions, `abg-fwd.h` for `ABG_ASSERT`, `shared_ptr`, `weak_ptr`.
- Integration role: reusable low-level differencing utility for libabigail comparisons; generic over random-access iterators, so it can diff IR nodes, pointers, strings, or symbols.
- Risks:
  - `d_path_vec::at(long long)` non-const uses unchecked `operator[]`; negative/out-of-range accesses rely on algorithm correctness.
  - Coordinate system is shifted to `(-1,-1)` rather than textbook `(0,0)`, easy to misuse when modifying code.
  - `point::operator<` / `>` require both coordinates to compare, not lexicographic order.
  - Recursive `compute_diff` can be hard to reason about for boundary cases and empty sequences.
- Study notes: start from `compute_diff(...)`, then `compute_middle_snake(...)`, then the forward/reverse D-path helpers. The comments are unusually dense and describe the paper-to-implementation mapping.

## `sources/libabigail/include/abg-dwarf-reader.h`
- Purpose: declares DWARF-specific entry points for building `corpus` objects and symbol lookups from ELF files containing DWARF debug info.
- Important symbols:
  - `create_reader`, `reset_reader`: lifecycle for `elf_based_reader`.
  - `read_corpus_from_elf`: main deserialization entry point with `fe_iface::status`.
  - `lookup_symbol_from_elf`, `lookup_public_function_symbol_from_elf`: symbol query helpers.
- Dependencies: `libdwfl` via `<elfutils/libdwfl.h>`, `abg-corpus.h`, `abg-suppression.h`, `abg-elf-based-reader.h`.
- Integration role: DWARF frontend on top of the generic ELF reader stack; bridges binary/debug-info parsing into libabigail IR.
- Risks:
  - API exposes multiple booleans (`read_all_types`, `linux_kernel_mode`, `demangle`) that affect behavior but are not strongly typed.
  - Status propagation is externalized; callers must inspect `fe_iface::status`.
- Study notes: pair this with `abg-elf-based-reader.h` and `abg-fe-iface.h` to understand construction flow and frontend options.

## `sources/libabigail/include/abg-elf-based-reader.h`
- Purpose: common abstract base for readers that consume ELF plus richer debug formats such as DWARF or CTF.
- Important symbols:
  - `class elf_based_reader : public elf::reader`
  - Overloads of `initialize(...)`
  - `read_and_add_corpus_to_group(...)`
  - pure virtual `initialize(..., bool load_all_types, bool linux_kernel_mode)`
- Dependencies: `abg-elf-reader.h`, `abg-corpus.h`, STL memory/string.
- Integration role: layering point between raw ELF access (`elf::reader`) and format-specific debug readers; shared object for corpus-group workflows.
- Risks:
  - Uses raw `priv*` pimpl rather than smart pointer; destructor correctness matters.
  - Multiple `initialize` overloads can obscure which path a subclass must honor.
- Study notes: this file is mostly interface glue; concrete behavior will live in DWARF/CTF implementations.

## `sources/libabigail/include/abg-elf-reader.h`
- Purpose: declares the generic ELF frontend that opens ELF files, exposes symbol/debug sections, and can build a symbol-only `corpus`.
- Important symbols:
  - `enum elf_type`
  - `class elf::reader : public fe_iface`
  - ELF/DWARF/CTF/BTF probes: `has_dwarf_debug_info`, `find_ctf_section`, `find_btf_section`, `refers_to_alt_debug_info`.
  - Symbol queries: `function_symbol_is_exported`, `variable_symbol_is_exported`, undefined-symbol lookups.
  - Metadata loaders: `load_dt_soname_and_needed`, `load_elf_architecture`, `load_elf_properties`.
  - Utility functions: `get_soname_of_elf_file`, `get_type_of_elf_file`.
- Dependencies: `libdwfl`, `abg-fe-iface.h`, `abg-ir.h`, `abg-suppression.h`.
- Integration role: lowest ELF-aware frontend; provides file handles, symbol table access, and shared plumbing reused by higher readers.
- Risks:
  - Large surface area mixes file-format probing, symbol lookup, and corpus construction in one interface.
  - Returns raw `Elf*`, `Dwarf*`, `Elf_Scn*`; lifetime/ownership is implicit.
- Study notes: read this before `abg-dwarf-reader.h`; it defines the common ELF capabilities DWARF readers extend.

## `sources/libabigail/include/abg-fe-iface.h`
- Purpose: base interface for all libabigail frontends that deserialize some source format into IR/corpus objects.
- Important symbols:
  - `fe_iface::status`: bitmask-like read status values.
  - `options_type`: shared frontend options (`load_all_types`, `load_undefined_interfaces`, logging, kernel mode, ODR assumptions).
  - Corpus/group management: `corpus()`, `corpus_group()`, `main_corpus_from_current_group()`, `should_reuse_type_from_corpus_group()`.
  - Export bookkeeping: `add_fn_to_exported_or_undefined_decls`, `add_var_to_exported_or_undefined_decls`.
  - Pure virtual `read_corpus(status&)`.
- Dependencies: `abg-ir.h`, `abg-suppression.h`.
- Integration role: central abstraction that unifies ABIXML, ELF, DWARF, and other readers under shared options/state.
- Risks:
  - `status` is an enum used as bitflags; correctness depends on helper operators declared below.
  - Holds mutable frontend state and corpus-group reuse policy in one object, so reinitialization order matters.
- Study notes: treat `options_type` as the runtime policy object for all readers; many later APIs thread `environment&` plus frontend options through this base.

## `sources/libabigail/include/abg-fwd.h`
- Purpose: massive forward-declaration and shared-type hub for libabigail, plus common typedefs and utility declarations.
- Important symbols:
  - Namespace-wide `using` imports (`shared_ptr`, `weak_ptr`, `vector`, `string`, etc.).
  - Forward declarations for comparison, regex, IR types, suppressions, symtab, plus many shared_ptr/weak_ptr typedefs.
  - A very large catalog of IR helper declarations: scope/type queries, lookup helpers, pretty printers, demangling, canonicalization helpers.
  - `ABG_ASSERT` macro wrapper preserving side effects even under `NDEBUG`.
- Dependencies: standard library, POSIX `regex_t`, `abg-interned-str.h`.
- Integration role: common include intended to reduce cyclic dependencies across the IR and frontend layers.
- Risks:
  - Very broad namespace pollution via `using namespace std::rel_ops;` and top-level `using` declarations.
  - Header size and declaration density increase compile-time and cognitive overhead.
  - Duplicated/overloaded declarations are easy to misread without implementation context.
- Study notes: use this as an index of the public IR helper surface; for ownership conventions, pair it with `abg-ir.h`.

## `sources/libabigail/include/abg-hash.h`
- Purpose: declares hashing state management and hash functors for IR nodes and substructures.
- Important symbols:
  - `enum hashing_state`: tracks incremental/cyclic/subtype hashing phases.
  - Utility functions: `deserialize_hash`, `serialize_hash`, `combine_hashes`, `fnv_hash`, `hash(...)`.
  - Per-node hashing-state accessors: `get_hashing_state`, `set_hashing_state`, recursion markers.
  - Nested hasher structs for `decl_base`, `type_base`, `type_decl`, `qualified_type_def`, `pointer_type_def`, `reference_type_def`, `ptr_to_mbr_type`, `array_type_def`, `enum_type_decl`, `typedef_decl`, `function_type`, `method_type`, `member_base`, `class_or_union`, `class_decl`, `union_decl`.
- Dependencies: `abg-ir.h`, integer/string headers.
- Integration role: enables memoized structural hashing of ABI IR, likely for canonicalization, lookup, and diff acceleration.
- Risks:
  - Hashing API is tightly coupled to mutable per-node hashing state; misuse can produce stale or partial cached hashes.
  - Cycle handling is explicit and nontrivial; recursive type graphs are a correctness hotspot.
- Study notes: read alongside `type_or_decl_base::hash_value()` declarations in `abg-ir.h` to understand where caching hooks in.

## `sources/libabigail/include/abg-ini.h`
- Purpose: declares an in-memory model and parser/writer API for INI-style config files plus a small function-call-expression parser.
- Important symbols:
  - Property hierarchy: `property`, `simple_property`, `list_property`, `tuple_property`.
  - Value hierarchy: `property_value`, `string_property_value`, `list_property_value`, `tuple_property_value`.
  - `config` and nested `config::section`.
  - Parsing/writing helpers: `read_sections`, `read_config`, `write_sections`, `write_config`.
  - `function_call_expr` and `read_function_call_expr`.
- Dependencies: STL streams/strings/vectors, smart pointers.
- Integration role: configuration substrate for libabigail tooling and suppression/config parsing.
- Risks:
  - Polymorphic tree model relies on runtime type tests like `is_string_property_value`; callers must downcast carefully.
  - `as_string()` exists on composite values too, so stringification semantics matter.
- Study notes: tuple/list support means this is richer than flat INI parsing; the `function_call_expr` parser likely supports embedded DSL-like config values.

## `sources/libabigail/include/abg-interned-str.h`
- Purpose: interned string facility used across libabigail for fast identity/equality and reduced string duplication.
- Important symbols:
  - `interned_string`: lightweight wrapper over `std::string*` with pointer-identity equality for interned-to-interned comparisons.
  - Conversion and comparison operators against `std::string`.
  - `hash_interned_string`: hashes underlying pointer value.
  - `interned_string_pool`: owns distinct strings and creates `interned_string` handles.
- Dependencies: STL strings, hashing, unordered containers.
- Integration role: foundational performance primitive used throughout IR naming/maps (`interned_string` appears heavily in `abg-ir.h` and `abg-fwd.h`).
- Risks:
  - Value semantics depend on pool lifetime; pointer-backed handles become invalid if pool ownership is mishandled.
  - `operator string()` materializes copies, so careless conversion can defeat interning benefits.
  - Lexicographic `<` converts to strings and is not O(1).
- Study notes: the design intentionally keeps `interned_string` pointer-sized; most map/set APIs in the IR use it as a canonical key type.

## `sources/libabigail/include/abg-ir.h`
- Purpose: main internal representation of libabigail ABI artifacts: environment, locations, scopes, types, declarations, functions, classes, symbols, templates, visitors, and comparison/change machinery.
- Important symbols:
  - Core infrastructure: `environment`, `location`, `location_manager`, `translation_unit`, `type_maps`.
  - Base hierarchy: `type_or_decl_base`, `decl_base`, `scope_decl`, `type_base`.
  - Type nodes: `type_decl`, `qualified_type_def`, `pointer_type_def`, `reference_type_def`, `ptr_to_mbr_type`, `array_type_def::subrange_type`, `enum_type_decl`, `typedef_decl`, `function_type`, `method_type`, `class_decl`, `union_decl`.
  - Declaration nodes: `var_decl`, `function_decl`, `function_decl::parameter`, `method_decl`, namespace/template declarations.
  - ELF-facing IR: `elf_symbol` and `elf_symbol::version`.
  - Traversal/comparison: `ir_node_visitor`, `change_kind`, many `equals(...)` overloads.
- Dependencies: `abg-cxx-compat.h`, `abg-fwd.h`, `abg-traverse.h`, `abg-config.h`, STL containers/algorithms.
- Integration role: central ABI model consumed by readers, hashers, diff engines, suppressions, and output backends.
- Risks:
  - Extremely large API surface with many ownership conventions (`shared_ptr` for owners, `weak_ptr` for type references, raw pointers in some pimpl/context spots).
  - Multiple inheritance is pervasive (`decl_base` + `type_base`, template/member wrappers), making construction/equality/canonicalization subtle.
  - Caching of names/hash values and manual friend-heavy mutation increases invalidation complexity.
  - Performance-sensitive raw `priv*`/manual pimpl choices mean lifetime bugs would be severe.
- Study notes: begin with the comments on memory management, then `environment`, `translation_unit`, `type_or_decl_base`, and only then the derived node classes. The file is the conceptual center of the repository subset.

## `sources/libabigail/include/abg-libxml-utils.h`
- Purpose: thin libxml2 utility layer wrapping raw XML reader/string pointers in shared pointers and exposing escaping helpers.
- Important symbols:
  - `reader_sptr`, `xml_char_sptr`
  - deleters `textReaderDeleter`, `charDeleter`
  - reader constructors: `new_reader_from_file`, `new_reader_from_buffer`, `new_reader_from_istream`
  - string conversion: `xml_char_sptr_to_string`
  - macros for common libxml calls: `XML_READER_GET_NODE_NAME`, `XML_READER_GET_NODE_TYPE`, `XML_READER_GET_ATTRIBUTE`, `XML_NODE_GET_ATTRIBUTE`, `CHAR_STR`
  - XML escape/unescape helpers for strings/comments
  - `sptr_utils::build_sptr` specializations for `xmlTextReader` and `xmlChar`
- Dependencies: libxml2, streams/memory, `abg-sptr-utils.h`.
- Integration role: shared XML plumbing used by ABIXML reader/writer code to keep libxml resource management uniform.
- Risks:
  - Macro-based wrappers can obscure types and evaluation rules.
  - The API mixes RAII wrappers with raw libxml node pointers (`xmlNodePtr`), so ownership remains partially manual.
- Study notes: this is infrastructure, not parsing policy; pair it with `abg-reader.h` for actual ABIXML ingestion.

## `sources/libabigail/include/abg-reader.h`
- Purpose: declares ABIXML frontend entry points for reading translation units, corpora, and corpus groups from files, buffers, and streams.
- Important symbols:
  - `read_translation_unit_from_file/buffer/istream`
  - `read_translation_unit(fe_iface&)`
  - `create_reader(...)` overloads
  - `read_corpus_from_abixml`, `read_corpus_from_abixml_file`
  - `read_corpus_group_from_input/abixml/abixml_file`
  - `consider_types_not_reachable_from_public_interfaces`
  - optional debug helper `load_canonical_type_ids`
- Dependencies: `abg-corpus.h`, `abg-suppression.h`, `abg-fe-iface.h`, streams.
- Integration role: XML-based frontend parallel to ELF/DWARF readers; converts libabigail’s native XML serialization back into IR/corpus objects.
- Risks:
  - Function naming is broad and overload-heavy; caller must choose between translation unit, corpus, and corpus-group entry points carefully.
  - Behavior toggles such as reachability handling are side-effectful on `fe_iface`.
- Study notes: this is the ABIXML-facing mirror of the ELF reader stack; compare with `abg-dwarf-reader.h` for frontend symmetry.

## `sources/libabigail/include/abg-regex.h`
- Purpose: small wrapper layer around POSIX `regex_t` with RAII, generation, and matching helpers.
- Important symbols:
  - `regex_t_sptr`, `regex_t_deleter`
  - `escape` helper for regex-safe stream output
  - `generate_from_strings`
  - `compile`, `match`
  - `sptr_utils::build_sptr<regex_t>` specializations
- Dependencies: POSIX `<regex.h>`, STL strings/vectors, `abg-sptr-utils.h`.
- Integration role: utility for suppression matching and name/type filtering elsewhere in libabigail.
- Risks:
  - POSIX regex semantics differ from C++ `std::regex`; callers need to know the underlying engine expectations.
  - Error-reporting surface is minimal in this header; failures likely appear as null/false at call sites.
- Study notes: lightweight utility only; the key design choice is wrapping `regex_t` in shared ownership with proper `regfree` cleanup.
