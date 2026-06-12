# Research: sources/gcc/gcc/cp/type-utils.h

## Purpose

`type-utils.h` is a narrow C++ frontend helper header for querying the outer syntactic shape of GCC type trees. Its only exported utility, `find_type_usage`, walks inward from a declaration or wrapper type toward the core type-specifier and returns the first node that matches a caller-supplied predicate. The surrounding comment makes its intended use explicit: detect surface features such as `auto` or concept identifiers without performing a full recursive search through arbitrary nested type structure.

## Important APIs/Data Structures

The file exposes one inline API:

- `find_type_usage(tree t, bool (*pred)(const_tree))`: applies `pred` to the current node, then recursively strips one layer of type wrapper at a time until a match is found or the scan reaches a non-wrapper leaf.

The implementation recognizes a specific set of wrapper/tree kinds:

- `POINTER_TYPE`
- `REFERENCE_TYPE`
- `PARM_DECL`
- `OFFSET_TYPE`
- `FUNCTION_TYPE`
- `METHOD_TYPE`
- `ARRAY_TYPE`

For pointer-to-member-function records, it uses `TYPE_PTRMEMFUNC_P` plus `TYPE_PTRMEMFUNC_FN_TYPE` and then descends through the function type's `TREE_TYPE` to reach the referenced type-specifier.

The API is intentionally tree-oriented rather than template- or AST-class-oriented. It depends on GCC's `tree`/`const_tree` representation and `TREE_CODE`/`TREE_TYPE` accessors rather than defining any new data structures.

## Control Flow

Control flow is simple and linear:

1. Call `pred` on the current node `t`.
2. If `pred` succeeds, return `t` immediately.
3. Otherwise inspect `TREE_CODE(t)`.
4. If the node is one of the supported wrappers, recurse on `TREE_TYPE(t)`.
5. If the node is a pointer-to-member-function record, recurse into the pointee function's return type path.
6. If none of those cases apply, return `NULL_TREE`.

This means the traversal is deliberately shallow in semantic scope even when recursion depth is greater than one. It follows only the declaration's direct wrapper spine and never scans sibling subtrees, parameter lists, template arguments, or nested member types.

## Dependencies

`type-utils.h` assumes GCC C++ frontend tree infrastructure is already available through the includer. It uses:

- `tree` and `const_tree`
- `enum tree_code`
- `TREE_CODE`
- `TREE_TYPE`
- `TYPE_PTRMEMFUNC_P`
- `TYPE_PTRMEMFUNC_FN_TYPE`
- `NULL_TREE`

There are no direct `#include` dependencies in this header beyond the surrounding frontend include graph, which keeps it lightweight and safe for broad inclusion.

## Integration Points

The header is designed for parse/semantic code that needs to answer "does this declaration's top-level type spelling involve X?" without normalizing or deeply traversing the whole type graph. The file comment calls out `auto` and concept identifiers as the primary use cases, which makes this helper a bridge between parser-produced syntactic trees and semantic checks that care about retained type-specifier syntax.

Because the helper accepts an arbitrary predicate, it is also a reusable hook for other front-end queries that fit the same constrained traversal model. Callers provide the meaning; this header supplies the wrapper-stripping mechanics.

## Risks

The helper intentionally does not walk the full type. That is correct for its documented use case, but it is also the main misuse risk: callers may incorrectly assume it can find usages buried in template arguments, function parameter types, nested declarators, or deeper substructure.

The pointer-to-member-function branch is also subtle. It peels through `TYPE_PTRMEMFUNC_FN_TYPE` and then `TREE_TYPE(...)`, which targets the function's referenced type-specifier path, not the enclosing class component. A caller looking for class-side usage would not get it from this helper.

Because it is inline and recursive, any future expansion of supported wrapper kinds must preserve the current "outer spine only" semantics. Broadening it accidentally into deep traversal would change behavior for existing callers.

## Test/Build Signals

Useful validation signals for this header are small semantic tests that confirm:

- a predicate can detect `auto` through wrappers like references, pointers, arrays, and parameter declarations;
- a predicate does not match unrelated nested structure such as function parameter lists or template arguments;
- pointer-to-member-function declarations still reach the expected underlying type-specifier path;
- unmatched scans return `NULL_TREE` rather than a partially related node.

Build-wise, the main signal is successful inclusion across C++ frontend translation units. Since the file is header-only and inline, compile coverage from code paths that inspect declaration syntax is the practical integration check.
