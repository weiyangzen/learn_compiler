# Research: sources/gcc/gcc/analyzer/known-function-manager.cc

## Purpose
Implements registration, ownership, and lookup logic for analyzer `known_function` models keyed by builtin id, internal-fn id, plain identifier, or `std::` identifier.

## Important APIs/Data Structures
- Constructor/destructor initialize and free the manager's owned handler tables.
- Registration methods: `add(const char *)`, `add_std_ns`, `add(enum built_in_function)`, `add(enum internal_fn)`.
- Lookup methods: `get_match`, `get_internal_fn`, `get_normal_builtin`, `get_by_identifier`, `get_by_identifier_in_std_ns`.
- Storage:
  - `m_map_id_to_kf` for ordinary identifiers.
  - `m_std_ns_map_id_to_kf` for `std::` names.
  - `m_combined_fns_arr` for builtin/internal-fn indexed handlers.

## Control Flow
- Registration interns names with `get_identifier` and stores raw pointers released from `unique_ptr`.
- `get_match` first prefers normal builtins, validating call compatibility with `gimple_builtin_call_types_compatible_p`.
- If the decl is in `std::`, lookup happens in the C++ map and additionally checks `matches_call_types_p`.
- Non-translation-unit decl contexts are rejected for plain identifier lookup, reducing accidental matches on methods or nested contexts.

## Dependencies
- `analyzer/common.h`, `diagnostic-core.h`, `stringpool.h`.
- Analyzer headers: `known-function-manager.h`, `region-model.h`, `call-details.h`.

## Integration Points
- Populated by `register_known_functions` and potentially plugins.
- Queried at call sites to select the correct `known_function` before transfer logic runs.
- Supports both builtin-code dispatch and user-visible spelling dispatch.

## Risks
- Manual ownership using released raw pointers means duplicate registration or future refactors must preserve destructor discipline.
- Matching by name plus `matches_call_types_p` is intentionally permissive; ambiguous overload-like cases can still be delicate.
- Context filtering for non-namespace decls avoids false matches but may miss legitimate wrapped declarations.

## Test/Build Signals
- Built under `ENABLE_ANALYZER`.
- Logging in registration helps debug catalog construction.
- No local selftests here; coverage likely comes from end-to-end known-function behavior tests.
