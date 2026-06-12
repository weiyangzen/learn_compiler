# Research: sources/gcc/gcc/cobol/symbols.h

## Purpose
`symbols.h` is the central declaration surface for the COBOL front end's symbol system. It defines the main symbol-bearing data structures, type/classification enums, helper predicates, and lookup/update APIs that other translation units use to build, query, and validate COBOL program state.

## Important APIs/Data Structures
`cbl_dialect_t` and the related helpers (`cobol_dialect_set`, `dialect_gcc`, `dialect_ibm`, `dialect_mf`, `dialect_gnu`, `dialect_has`) model active dialect flags and expose lightweight policy checks. `cbl_gcobol_feature_t` and `cobol_gcobol_feature_set` do the same for implementation-specific feature toggles.

`cbl_field_t` is the dominant data structure in this header. It stores symbol-table identity (`parent`, `our_index`, `level`, `name`, `file`), semantic typing (`type`, `usage`, `attr`), data layout (`offset`, `occurs`, `data`, `codeset`), linkage metadata, and GCC IR hooks (`var_decl_node`, `data_decl_node`). Its methods encode front-end invariants such as attribute management, encoding selection, size/capacity calculations, initialization handling, and numeric/constant classification.

`field_key_t` and `elem_key_t` are case-insensitive map keys keyed by `(program, name)`. They are the natural index types for symbol lookup layers, especially for field resolution by program scope.

`symbol_elem_t` is the tagged union wrapper for all symbol-table entries. It stores a `symbol_type_t`, owning program id, and a union over field, label, special-name, locale, alphabet, file, and section payloads. The `symbol_elem_of(...)` helpers provide reverse casts from embedded payload pointers back to the enclosing symbol record.

The symbol-table API is declared here: `symbols_begin`, `symbols_end`, `symbol_at`, `symbol_redefines`, `build_symbol_map`, `update_symbol_map`, `update_symbol_map2`, `finalize_symbol_map2`, `symbol_find`, `symbol_find_of`, `symbol_field_add`, `symbol_file_add`, `symbol_label_add`, and related constructors/accessors. `field_at` is an inline convenience adapter over `symbol_at`.

`current_tokens_t` and its nested `tokenset_t` bridge token ids to textual keywords. The class owns `token_names`, alias mappings, and COBOL-WORD reservation state, exposing `find`, `equate`, `undefine`, `substitute`, `reserve`, `redefined_as`, and `name_of`.

## Control Flow
Most of the header is declarative, but the inline helpers expose important control-flow rules. `is_numeric` classifies field types through an exhaustive switch and escalates unexpected values via `cbl_internal_error`. `field_key_t`/`elem_key_t` enforce case-insensitive ordering and equality, which means later lookup layers inherit COBOL-style name matching rather than bytewise identity.

`cbl_field_t::codeset_t` contains the densest inline behavior. Its `set(...)` overloads progressively resolve encoding from explicit directives, default sources, or picture fragments, while rejecting inconsistent state. The picture-based overload uppercases the fragment and dispatches by the first character, distinguishing display, national, and UTF-8 cases.

`symbol_elem_t` copy/assignment flows through `copy_by_type`, so the active union member is selected strictly by the `type` tag. The reverse-cast helpers use `offsetof` plus `reinterpret_cast`, making correct tag/payload pairing a hard requirement throughout the symbol subsystem.

`current_tokens_t::tokenset_t` maintains a dynamic token namespace. `equate`, `undefine`, `substitute`, and `reserve` all normalize names to lowercase, enforce one-shot COBOL-WORD usage via the `cobol_words` set, and update the `tokens` alias map. `name_of` converts parser token numbers into indexes in the generated `token_names` vector after subtracting the parser's offset bias.

## Dependencies
The header depends heavily on GCC and COBOL front-end types that are assumed to exist before inclusion, including `cbl_field_type_t`, `cbl_field_attr_t`, `cbl_encoding_t`, `YYLTYPE`, `tree`, diagnostic identifiers, and various COBOL-specific enums and structs. It also relies on standard containers and algorithms from `<map>`, `<set>`, `<list>`, `<vector>`, and `<algorithm>`.

Several declarations show that implementation is split across multiple translation units: symbol creation and mutation, field validation, token lookup, numeric moves, program/label lookup, temporary management, and section/file handling are only declared here.

## Integration Points
This header is the shared contract between parsing, scanning, semantic analysis, and code generation. Parser-facing code can create and resolve symbols through the `symbol_*` functions. Semantic passes can inspect `cbl_field_t` attributes, occurrences, encodings, and redefinition chains. Scanner/token infrastructure integrates through `current_tokens_t`, which expects a generated token-name initializer and supports runtime keyword aliasing and reservation behavior.

The presence of GCC `tree` members inside `cbl_field_t` also makes this header part of the boundary between front-end symbol semantics and GCC IR lowering.

## Risks
The file centralizes a very large number of unrelated responsibilities. Changes to field layout, symbol tagging, token handling, or dialect flags can ripple across many front-end phases.

`symbol_elem_t` uses a manual tagged union plus reverse pointer arithmetic. Any mismatch between `type`, active union member, and accessor use can become undefined behavior.

Case-insensitive keying is deliberate, but it means name collisions are easy to introduce accidentally if a caller assumes case-sensitive distinctions.

`current_tokens_t::tokenset_t::name_of` depends on a hard-coded token-number offset and asserts on bounds. Parser token numbering changes can silently invalidate this mapping until runtime.

`cbl_field_t::offset` is documented as overloaded for temporaries, which makes its meaning context-sensitive and easy to misuse in later layout or codegen paths.

## Test/Build Signals
The header exposes multiple internal assertions (`assert`, `gcc_assert`, `gcc_unreachable`, `cbl_internal_error`) instead of self-contained tests, so many invariants are intended to fail fast during parser or semantic execution.

The token-name machinery contains an explicit comment that `token_names` is initialized from a generated header file, which is a build-time contract rather than a local definition. That is a strong signal that successful builds depend on generation steps remaining aligned with the token numbering scheme expected by `current_tokens_t`.
