# Research: sources/coccinelle/parsing_c/includes_cache.mli

## Purpose
This interface exposes the cross-file include/type cache used by the C parser. It defines the contract for recording include edges, indexing declarations by name, querying typed definitions, and tracking which files have already been parsed.

## Important APIs/Data Structures
- `add_to_dependency_graph` and `print_dependency_graph` manage the include graph.
- `cache_exp` describes the requested category of a name lookup.
- `cache_return` describes the semantic result returned from cache-backed lookups.
- `extract_names` indexes names from an `Ast_c.program`.
- `get_types_from_name_cache` performs on-demand typed lookup using a supplied parse callback.
- `has_been_parsed` and `add_to_parsed_files` expose parsed-file bookkeeping.

## Control Flow
- The interface implies a two-step workflow: first record include and name information, then query it later with `get_types_from_name_cache`.
- Parsed-file tracking is separate, letting include handling short-circuit repeated work before or after cache extraction.

## Dependencies
- The signatures reference `Common.filename`, `Ast_c.program`, `Ast_c.fullType`, `Ast_c.exp_type`, `Ast_c.structUnion`, and `Ast_c.structType`.
- The callback argument to `get_types_from_name_cache` shows that this module does not own parsing itself; it delegates AST construction to its caller.

## Integration Points
- `parse_c.ml` is the obvious caller because the interface mixes include graph updates, AST extraction, and parsed-file tracking.
- Any later semantic phase can use `cache_return` values to recover typedefs, enum constants, or struct/union names from included files.

## Risks
- The interface exposes mutable global behavior without any reset API, so isolation between runs must come from external orchestration.
- `cache_return` is intentionally broad; callers must handle heterogeneous results carefully.

## Test/Build Signals
- The `.mli` gives strong compile-time guarantees about the shapes of cached data.
- There are no explicit tests or validation routines exposed here; runtime behavior depends on the `.ml` visitor logic.
