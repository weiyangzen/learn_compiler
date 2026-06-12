# Research: sources/gcc/gcc/analyzer/function-set.h

## Purpose
Declares a minimal immutable set abstraction for sorted function names used by the analyzer.

## Important APIs/Data Structures
- `function_set`: stores `const char * const *m_names` plus `m_count`.
- Public operations: `contains_name_p`, `contains_decl_p`, `assert_sorted`, `assert_sane`.
- Constructor explicitly documents the sorted-array precondition.

## Control Flow
- Callers construct the set once from static arrays and perform repeated membership tests.
- Debug/checking builds can validate ordering and lookup integrity via the assertion helpers.

## Dependencies
- Uses GCC `tree` type in `contains_decl_p`.
- Otherwise deliberately lightweight and header-only for construction.

## Integration Points
- Serves as a shared primitive for analyzer code that needs fast name-based membership testing without heap-owning containers.

## Risks
- No ownership of the backing array; lifetime must outlive the `function_set`.
- Sortedness is a contract, not enforced in release builds.

## Test/Build Signals
- Test hooks are declared indirectly through assertion helpers and implemented in the `.cc` file selftests.
