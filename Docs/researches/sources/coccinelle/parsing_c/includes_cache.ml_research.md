# Research: sources/coccinelle/parsing_c/includes_cache.ml

## Purpose
This implementation keeps two kinds of cross-file parser state: an include dependency graph and a name cache keyed by identifier. It lets later parsing stages ask "which included file probably defines this name?" and only trusts results that are reachable through the include graph.

## Important APIs/Data Structures
- `dependency_graph`: mutable `Ograph_simple` graph of header/file relationships.
- `cache_exp`: classification of cached names as field, enum constant, variable/function, or typedef.
- `cache_return`: recovered semantic payload, including typedef types, variable/function types, enum constants, and struct/union definitions.
- `name_cache`: `Hashtbl` from identifier to `(filename * cache_exp) list`.
- `seen_files`: `StringSet` tracking parsed headers.

## Control Flow
- `add_to_dependency_graph` inserts nodes and edges on every include relationship.
- `extract_names` walks an `Ast_c.program` using `cache_name_visitor` and records names from declarations, struct fields, and enum constants.
- `get_types_from_name_cache` filters cached candidates by requested `cache_exp` kinds and by reachability in the include graph, parses the chosen file with `parse_fn`, and re-visits that AST with `get_type_visitor` to reconstruct typed results.
- `has_been_parsed` and `add_to_parsed_files` gate repeated header parsing.

## Dependencies
- Uses `Common`, `Ast_c`, `Visitor_c`, and `Lib_parsing_c`.
- Depends on `Includes` policy flags such as `include_headers_for_types` and `is_header`.
- Uses `Ograph_simple.Make` to build the mutable dependency graph.

## Integration Points
- `parse_c.ml` calls `add_to_dependency_graph`, `extract_names`, `has_been_parsed`, and `add_to_parsed_files` while recursively handling includes.
- Consumers that need delayed type lookup can call `get_types_from_name_cache` with a parser callback.

## Risks
- The name cache is global and mutable, so stale entries can leak across parse sessions if callers do not manage lifecycle carefully.
- `get_types_from_name_cache` selects the first reachable matching file, so ambiguous names across headers can yield non-deterministic or incomplete results depending on insertion order.
- Graph/path checks assume include edges are complete; missing edges suppress otherwise valid lookups.

## Test/Build Signals
- The file contains no self-test hooks.
- The main correctness signals are the visitor structure, explicit comments about include reachability, and the fact that the implementation is wired into recursive include parsing rather than standalone execution.
