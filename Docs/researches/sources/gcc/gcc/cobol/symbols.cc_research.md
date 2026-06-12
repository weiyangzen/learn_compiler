# Research: sources/gcc/gcc/cobol/symbols.cc

## Purpose
`symbols.cc` is the central symbol-table and semantic-object implementation unit for the COBOL front end. It owns symbol storage, symbol indexing, field/file/label metadata management, temporary and literal allocation, encoding conversion for field values, forward-reference resolution, file-key handling, and much of the post-parse symbol validation/update pipeline. Within the listed file set, it is the dominant semantic-state hub.

## Important APIs and Data Structures
- Global symbol storage:
  - `symbol_table_t symbols` tracks backing file descriptor, mmap capacity, element count, first-program offset, procedure boundary, special-register indexes, label maps, and old-to-new mapping ranges.
  - `symbol_pair_t` records a mapped symbol-array range so pointer-to-index conversion remains valid after table growth.
  - `field_locs` maps field indexes to `YYLTYPE` for precise diagnostics.
- Core symbol-table APIs:
  - `symbol_table_extend()` doubles storage using `tmpfile`, `ftruncate`, and `mmap`, preserving previous mappings instead of unmapping them.
  - `symbol_at_impl()`, `symbol_at()`, `symbol_index()`, `symbol_index(const symbol_elem_t*)`, `field_index(...)`, `symbol_parent(...)`.
  - `symbol_table_init()` seeds the table with built-in constants and special registers.
  - `symbols_update(size_t first, bool parsed_ok)` is the main post-parse reconciliation pass.
- Field/file helpers and semantic queries:
  - `symbol_redefines`, `symbol_redefines_root`, `symbol_explicitly_redefines`, `symbol_field_capacity`, `is_variable_length`, `dimensions`, `symbol_record_file`, `symbol_file_record_sizes`, `symbol_field_type`.
  - `symbol_field_forward(size_t)` and `symbol_forward_to(size_t)` resolve forward references.
  - `symbol_file(...)`, `symbol_file_same_record_area(...)`, `symbol_file_record(...)`.
- Temporaries and literals:
  - `program_temporaries`, `temporaries_t temporaries`.
  - `new_temporary_impl`, `new_temporary`, `new_temporary_like`, `new_temporary_clone`, `new_temporary_decl`.
  - `new_literal`, `new_literal_2`, `new_literal_float`, `symbol_temporaries_free`, `symbol_temporary_location`.
- Encoding and field storage logic:
  - `cobol_alpha_encoding`, `cobol_national_encoding`.
  - `cbl_field_t::codeset_t::stride`, `cbl_field_t::holds_ascii`, `is_ascii`, `source_code_check`, `encode`, `set_capacity`, `add_capacity`, `char_capacity`.
- File-key and OCCURS support:
  - `cbl_occurs_t::key_alloc`, `field_add`, `key_field_add`, `index_add`, `key_of`, `subscript_ok`.
  - `cbl_key_t`, `cbl_file_key_t` constructors and methods (`offset`, `operator==`, `size`, `deforward`, `str`).
  - `cbl_file_t::deforward`, `keys_str`.
- Diagnostics and formatting helpers:
  - `ERROR_FIELD`, `WARNING_FIELD`, `symbols_dump`, `labels_dump`, stream operators for occurs bounds/field data/fields, `field_str`, `cbl_field_attr_str`, `cbl_encoding_str`, `cbl_figconst_str`.

## Control Flow
The file’s control flow revolves around lifecycle phases.

Initialization:
- `symbol_table_init()` creates the first mapped symbol table, seeds compiler-known constants/special registers, and establishes baseline symbol state for subsequent parsing.

Growth and lookup:
- As symbols are appended, `symbol_table_extend()` expands the mmap-backed array. Old mappings remain live so parser-held pointers into earlier mappings do not dangle.
- `symbol_at_impl()` resolves symbol indexes to elements and transparently rewrites `FldForward` field lookups into resolved definitions when available.

Post-parse reconciliation:
- `symbols_update(first, parsed_ok)` is the central validation pipeline.
- First pass over fields computes capacities, offsets, group shapes, level-66 aliases, OCCURS DEPENDING ON rewrites, and structural validity.
- Second pass validates encodings, constants, redefines/ODO constraints, typedef skipping, and parser callbacks (`parser_symbol_add`) when parse success allows codegen hookup.
- Final file pass computes record sizes, resolves file-level forward references, validates file definitions, and optionally calls `parser_file_add`.
- It then updates symbol maps, dumps debug state when enabled, and returns the procedure boundary or `0` on invalidity.

Temporary/literal management:
- `new_temporary_impl()` constructs a heap `cbl_field_t` skeleton based on requested field type, assigns generated names like `_stackN` or `_literalN`, initializes encoding defaults, and records it in `program_temporaries`.
- Higher-level helpers either reuse/free temporaries through `temporaries_t` or create literals keyed by value/quotedness/encoding.

Encoding conversion:
- `source_code_check()` and `encode()` iterate through candidate source encodings, using cached `iconv_t` handles from `iconv_cd()` to convert source literals into field storage encoding.
- Error paths distinguish conversion failure, truncation, and figconstant/hex-encoded special cases.

Forward/file-key resolution:
- `cbl_file_key_t::deforward()` rewrites each stored key field from forward references to concrete symbol indexes and validates organization-specific constraints, especially for relative files and file-description membership.
- `cbl_file_t::deforward()` applies similar logic to user status and all keys.

## Dependencies
- GCC internals: `tree`, `REAL_VALUE_TYPE`, numeric tree helpers, assertions, and assorted front-end support macros.
- System facilities: `tmpfile`, `fileno`, `ftruncate`, `mmap`, `msync`, `iconv`, `<search.h>` `lfind`, STL containers/algorithms/streams.
- COBOL front-end support: `cbldiag.h`, `util.h`, `inspect.h`, `genapi.h`, `symbols.h`, `gengen`/parser callbacks referenced indirectly.
- Runtime/library contracts: `../../libgcobol/ec.h`, `common-defs.h`, `io.h`, `charmaps.h`.
- Numerous external parser/codegen hooks: `parser_symbol_add`, `parser_file_add`, `update_symbol_map2`, `finalize_symbol_map2`, `build_symbol_map`, `calculate_capacity`, `update_block_offsets`, `verify_block`, `expand_picture`, `current_program_index`, `symbol_find`, and others referenced by name.

## Integration Points
- Serves as the semantic backbone for the parser: many other translation units create, query, and validate `cbl_field_t`, `cbl_file_t`, labels, locales, alphabets, and special registers through functions or methods implemented here.
- Feeds code generation through `parser_symbol_add`, `parser_file_add`, symbol maps, and persistent `var_decl_node`-linked field objects.
- Coordinates with diagnostics via stored source locations in `field_locs`, enabling later semantic checks to report parser-origin lines.
- Couples file semantics to runtime layout and I/O rules through record-area discovery, file key resolution, file status helpers, and encoding/character-map logic.
- Interacts with `structs.cc` and `show_parse.h` indirectly because those layers assume the field/file objects populated here are structurally valid and carry working declaration nodes and metadata.

## Risks
- The mmap-preserving growth strategy intentionally leaks old mappings for pointer stability; that is practical for compiler processes but raises memory-footprint complexity and makes lifetime assumptions subtle.
- `symbols.cc` is a very large mixed-responsibility file combining storage, validation, encoding, literals, files, and diagnostics. Local changes can produce distant regressions.
- Many invariants are enforced by assertions and internal errors rather than narrow types. Release/debug behavior may diverge around malformed symbol states.
- Forward-reference resolution is spread across several helpers (`symbol_at_impl`, `symbol_field_forward`, `symbol_forward_to`, file-key deforwarding), which increases the chance of partial resolution or inconsistent caller expectations.
- Temporary reuse is partially disabled (`temporaries_t::reuse` currently returns `NULL` early), so behavior may differ from the apparent intended allocator design and could hide stale bugs or cause avoidable allocation churn.
- Encoding conversion relies on mutable global default source-encoding state and cached `iconv_t` descriptors; this is efficient in a single-threaded compiler but non-reentrant and sensitive to ordering.
- File-key validation has organization-specific branches and implicit conventions around literal keys and offset-based matching; these are easy to mis-handle when extending file semantics.

## Test/Build Signals
- Build signals: this file is tightly coupled to GCC internals, libgcobol headers, parser callbacks, and POSIX APIs; interface drift in any of those layers is likely to break compilation.
- High-value tests include:
  - symbol-table growth beyond one mmap chunk while preserving symbol pointer validity
  - forward references in fields, file keys, and user status items
  - OCCURS DEPENDING ON rewrites and invalid variable-length redefine combinations
  - literal pooling, temporary allocation/freeing, and cloned temporary behavior
  - source-literal encoding fallback across UTF-8, locale-derived, and CP1252 paths
  - relative/indexed/sequential file-key validation and record-size derivation
  - numeric edited/value and subscript validation paths
- Debug/test hooks exist through `yydebug`, `dbgmsg`, `symbols_dump`, `labels_dump`, and location-aware `ERROR_FIELD` diagnostics.
