# Research: sources/gcc/gcc/algol68/a68-parser-debug.cc

## Purpose
This file provides parser-facing debug dump utilities for parse trees, mode lists, and imported module interface objects (`MOIF_T`). Its output is intended for developers diagnosing parser structure, symbol-table attachment, and mode/import state.

## Important APIs/data structures
- `a68_dump_parse_tree(NODE_T *p, bool tables, bool levels)` renders the parse tree as ASCII tree art.
- `a68_dump_modes(MOID_T *moid)` prints a linear mode list with pointer addresses and human-readable mode strings.
- `a68_dump_moif(MOIF_T *moif)` dumps module interface contents including modes, module extracts, indicants, priorities, identifiers, and operators.
- `a68_dump_parse_tree_1(...)` is the recursive helper that expands one phrase and its subbranches into `text_art::tree_widget` nodes.
- Uses GCC `text_art` classes, `pretty_printer`, `location_t`, and Algol 68 objects such as `NODE_T`, `MOID_T`, `MOIF_T`, and `EXTRACT_T`.

## Control flow
- Parse-tree dumping walks each phrase node, constructs a formatted label containing source location, node number, attribute name, optional symbol spelling, optional mode string, and optional table/level data, then recurses into `SUB(p)` before attaching the child widget.
- Mode strings are generated lazily with `a68_moid_to_string`; series modes with a single pack member are compacted to the member mode for readability.
- `a68_dump_parse_tree` builds the root widget, invokes the recursive helper, renders to a `text_art::canvas`, and prints through GCC’s diagnostic pretty-printer.
- `a68_dump_modes` is simpler: it linearly iterates through the mode list and prints pointer plus formatted mode, optionally requesting `indicant_value` expansion.
- `a68_dump_moif` constructs a multi-section tree: prelude, postlude, modes, module extracts, mode extracts, priority extracts, identifier extracts, and operator extracts. It falls back to textual mode rendering when a mode has no assembler label.

## Dependencies
- Heavy dependency on GCC infrastructure: `tree.h`, `diagnostic.h`, `text-art/*`, `pretty_printer`, and `global_dc`.
- Depends on Algol 68 helper APIs `a68_attribute_name`, `a68_get_node_location`, and `a68_moid_to_string`.
- Uses heap allocation helpers such as `xasprintf` and `xstrdup`.

## Integration points
- Intended for developer debugging during parser, mode, and module-interface work rather than end-user compilation output.
- Consumes data produced by the parser, symbol-table attachment, mode construction, and module revelation loading.
- The usefulness of this file depends directly on stable attribute naming and correct mode pretty-printing from `a68-moids-to-string.cc`.

## Risks
- Debug output includes raw pointers for tables and modes, which is useful for identity tracking but not stable across runs.
- The tree dump assumes source locations and node metadata are valid; partially initialized nodes could produce misleading debug output.
- It mixes C allocation helpers with C++ text-art objects, so future modifications need to preserve ownership hygiene.

## Test/build signals
- Build signal is successful linkage against GCC’s `text_art` and diagnostic subsystems.
- Functional signal is readable parse-tree and MOIF dumps during debugging sessions.
- Good validation would compare representative dumps for nodes with symbols, modes, nested branches, table annotations, and imported-module extracts with and without assembler labels.
