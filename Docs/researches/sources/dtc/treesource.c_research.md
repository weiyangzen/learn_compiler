# Research: sources/dtc/treesource.c

## Purpose
This file is dtc’s text-source ingress and pretty-printer for device trees. It parses DTS input into `struct dt_info`, enriches property values with type and phandle markers, and serializes trees back to DTS syntax with optional source-position annotations.

## Important APIs/data structures
- Entry points: `dt_from_source()` and `dt_to_source()`.
- Marker utilities: `add_marker`, `property_add_marker`, `add_string_markers`, `add_phandle_marker`, `guess_type_markers`.
- Formatting helpers: `write_propval_string`, `write_propval_int`, `write_propval`, `write_tree_source_node`.
- Core structures come from `dtc.h`: `struct dt_info`, `struct node`, `struct property`, `struct marker`, `struct reserve_info`, and `struct label`.

## Control flow
- `dt_from_source()` pushes a source file, points yacc at it, runs `yyparse()`, and aborts on parser or syntax errors.
- `dt_to_source()` prints DTS prologue flags, reserve entries, then recursively emits nodes and properties.
- During property emission, `guess_type_markers()` infers string, byte, 32-bit, or phandle chunks when explicit markers are absent.
- `add_phandle_marker()` resolves phandle cells back to node labels or full paths so source output can print `&label` references.

## Dependencies
- Depends on lexer/parser globals `yyin`, `yyparse`, and `yylloc`.
- Depends on source-position support from `srcpos.h`.
- Depends on DT endianness helpers like `dtb_ld16/32/64`.

## Integration points
- Sits between the parser frontend and the internal tree model.
- Shares marker semantics with YAML serialization in `yamltree.c`.
- Consumes global flags such as `annotate` and `quiet`, so behavior is coordinated with broader dtc CLI state.

## Risks
- Type guessing is heuristic; ambiguous binary payloads may round-trip as a different textual form.
- Marker ordering invariants are subtle and important for correct mixed-type emission.
- Errors resolve via `die()`, so callers cannot recover cleanly in-process.

## Test/build signals
- The presence of phandle relabeling and annotation output indicates this path is used for round-tripping and debugging, not only initial parsing.
- Assertions on string termination and integer widths show the printer expects well-formed internal data and will fail hard otherwise.
