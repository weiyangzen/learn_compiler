# Research: sources/gcc/gcc/gimple-builder.h

## Purpose
This header exposes a legacy convenience API for building simple GIMPLE assignment and cast statements. It is a declaration-only surface for callers that want compact statement construction helpers without depending on the implementation details in `gimple-builder.cc`.

## Important APIs/Data Structures
- `build_assign` overload set:
  - `build_assign(enum tree_code, tree, int, tree lhs = NULL_TREE)`
  - `build_assign(enum tree_code, gimple *, int, tree lhs = NULL_TREE)`
  - `build_assign(enum tree_code, tree, tree, tree lhs = NULL_TREE)`
  - Mixed `tree`/`gimple *` overloads for binary RHS construction.
- `build_type_cast(tree, tree, tree lhs = NULL_TREE)`
- `build_type_cast(tree, gimple *, tree lhs = NULL_TREE)`
- Return type is always `gassign *`, making the API specifically about assignment-form GIMPLE.

## Control Flow
The header itself provides declarations only, but the usage model is direct: callers select the overload matching their available operands, optionally pass an explicit LHS, and receive a newly built assignment statement. If the implementation is used without an explicit LHS, it synthesizes an SSA temporary.

## Dependencies
- Depends on GCC core types `tree`, `gimple`, `gassign`, `enum tree_code`, and `NULL_TREE`, which must already be visible to includers through broader GCC headers.

## Integration Points
- Serves as the public entry point for the corresponding implementation file.
- The comment `This API is legacy and should not be used in new code` is itself an important integration signal: existing callers may remain, but new subsystems should avoid deepening dependence on it.
- Because overloads accept both `tree` operands and `gimple *`, the API bridges builder code that works at slightly different abstraction levels.

## Risks
- The header does not constrain misuse beyond types; semantic assumptions, especially about `gimple *` arguments being assignments, are left to callers.
- Legacy status means the API may receive limited evolution support compared with newer construction helpers.
- Overload-heavy interfaces can hide ambiguous or unintended call-site behavior when implicit conversions are involved.

## Test/Build Signals
- Compilation is the primary signal: missing forward declarations or changed core GCC types would surface immediately.
- Downstream behavioral confidence comes from tests of passes that still use these helpers to emit assignments or casts.
- The legacy-warning comment suggests maintainers should watch for accidental new call sites during reviews rather than rely only on tests.
