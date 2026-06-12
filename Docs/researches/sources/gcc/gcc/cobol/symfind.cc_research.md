# Research: sources/gcc/gcc/cobol/symfind.cc

## Purpose
`symfind.cc` implements the COBOL symbol lookup indexes declared in `symbols.h`. Its job is to build searchable name maps from the underlying symbol table, prune invalid or placeholder entries, and resolve qualified field references against COBOL scope and ancestry rules.

## Important APIs/Data Structures
The file maintains two static indexes.

`symbol_map` is a `std::map<sym_name_t, std::vector<size_t>>`. Its key includes program id, symbol name, and parent id. Its value is an ancestry vector whose first element is the symbol itself and whose later elements walk outward through parents and file ownership.

`symbol_map2` is a `std::map<field_key_t, std::list<size_t>>`. It is a faster candidate index keyed only by `(program, field-name)`, with each value holding candidate symbol indexes that must be filtered by qualifier matching.

`sym_name_t` is the local key type for `symbol_map`. It performs case-insensitive comparison, orders by program then name then parent, and can test whether an entry belongs to the same program.

The exported routines are `update_symbol_map2`, `finalize_symbol_map2`, `build_symbol_map`, `update_symbol_map`, `symbol_find`, and `symbol_find_of`. Internally, key helpers include `is_data_field`, `field_structure`, `name_has_names`, `symbol_match2`, and `symbol_match`.

## Control Flow
Index construction happens in two layers.

`update_symbol_map2` is called as fields are added. It ignores most typedef-filtered literals and skips unresolved/placeholder kinds such as `FldForward` and `FldLiteralN`. For accepted fields it builds a `field_key_t` from the symbol program and field name, then appends the symbol index to the keyed candidate list.

`finalize_symbol_map2` performs a cleanup pass after population. It traverses every candidate list, removes any symbol whose field type is still `FldInvalid`, records now-empty keys, and erases those empty map entries. This prevents later lookups from resolving parser placeholders.

`build_symbol_map` constructs the richer ancestry map incrementally from the main `symbols` array. It transforms only newly appended symbols, inserts `field_structure(...)` results into `symbol_map`, advances a static `beg` cursor, and removes the sentinel empty-name entry.

`field_structure` builds the ancestry vector for a field symbol. It starts with the field's own index, then walks outward through parents. If a parent is a file symbol it records the file and stops. If a field redefines another field, it follows the redefined field for ancestry purposes so qualified lookup sees the redefining item under the redefined item's parent chain rather than as a child of the immediate redefining node.

Lookup first uses the cheap index, then validates qualifiers.

`name_has_names` receives a candidate symbol plus a list of `IN`/`OF` names in top-down order. It walks the symbol upward, matching names from the end of the list back toward the front. It rejects forward declarations, treats file-backed level-01 records specially by hopping to the file symbol, respects `REDEFINES` ancestry rules, and tracks whether a containing-program match is legal via the `global_e` attribute.

`symbol_match2` uses the last name in the qualifier list to pull candidate symbol indexes from `symbol_map2`. It filters candidates through `name_has_names`. If no matches are found in the current program, it recursively retries in the containing program and loosens locality once it reaches the outermost scope.

`symbol_match` converts the raw candidate indexes from `symbol_match2` into entries from `symbol_map`, preserving the richer ancestry vectors and reporting errors if a supposedly matched field is absent from the ancestry map.

`symbol_find` consumes that result set. If alias resolution for the current record is active, it narrows ambiguous matches to those whose outermost ancestor is the aliased level-01 record. It returns both the chosen symbol and a boolean indicating uniqueness; non-empty ambiguous sets still produce one symbol pointer plus `false`.

`symbol_find_of` is a variant that filters the matched set to members contained within a specified group symbol index and succeeds only when exactly one candidate remains.

## Dependencies
The file depends on the symbol model and accessors from `symbols.h`, especially `symbol_elem_t`, `cbl_field_t`, `field_key_t`, `symbol_at`, `field_at`, `symbol_index`, `cbl_field_of`, `cbl_file_of`, `cbl_label_of`, `symbol_redefines`, `symbols_begin`, and `symbols_end`.

It also uses front-end diagnostics and utility support pulled in through headers such as `util.h`, `cbldiag.h`, `inspect.h`, `genapi.h`, and runtime/common headers. Debug behavior is gated by the global parser debug flag `yydebug`.

## Integration Points
This translation unit is the implementation behind the symbol lookup declarations exposed in `symbols.h`. Any parser or semantic code that calls `symbol_find`, `symbol_find_of`, `build_symbol_map`, or the `*_map2` maintenance functions depends on this file to reflect the current contents of the underlying `symbols` storage.

The design also shows a clear phase boundary: symbol creation can happen before types are finalized, but successful lookup depends on `finalize_symbol_map2` and `build_symbol_map` cleaning out invalid placeholders and constructing ancestry metadata after enough parse context exists.

## Risks
The file maintains two partially redundant indexes. If callers update one path incorrectly or call finalization/build routines at the wrong time, lookup can diverge from the real symbol table.

`build_symbol_map` uses a static `beg` cursor and assumes monotonic append-only symbol growth. Any future symbol-table compaction, reordering, or reset behavior would require coordinated changes here.

Name matching depends on subtle COBOL semantics: containing-program scope, `GLOBAL` visibility, file-backed level-01 records, and `REDEFINES` ancestry. Small changes in those rules can alter ambiguity behavior in ways that are hard to detect from the map structures alone.

`symbol_find` returns a symbol even when uniqueness is false, so callers must honor the boolean. Treating the pointer as authoritative without checking uniqueness can mask ambiguous-reference bugs.

## Test/Build Signals
The implementation is assertion-heavy and debug-oriented. It uses `assert` for ancestry assumptions, symbol typing, and string-building success, and emits detailed `dbgmsg` traces when `yydebug` is enabled. That indicates expected verification comes from parser/debug runs rather than isolated unit tests.

There are explicit cleanup stages for `FldInvalid` and forward references, which is a strong signal that parser/build correctness depends on post-parse symbol-table normalization before semantic consumers start resolving names.
