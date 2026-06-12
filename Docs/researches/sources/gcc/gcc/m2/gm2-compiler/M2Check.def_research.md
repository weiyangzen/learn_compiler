# Research: sources/gcc/gcc/m2/gm2-compiler/M2Check.def

## Purpose
This module provides stricter, declaration-complete type compatibility checks than the more primitive base-type predicates alone.

## Important APIs/Data Structures
The API is intentionally small: `ParameterTypeCompatible`, `AssignmentTypeCompatible`, and `ExpressionTypeCompatible`. All three take a source token, a format string used for optional diagnostics, symbol IDs representing the involved types or expressions, and additional control flags such as `isvar`, `enableReason`, `strict`, and `isin`.

## Control Flow
Callers invoke these procedures after dependent declarations are complete. Each function both computes compatibility and, unless given an empty format string, can produce a targeted explanation. The parameter checker is the richest path because it also knows the owning procedure and parameter position.

## Dependencies
There are no explicit imports, which keeps the interface lightweight for semantic users.

## Integration Points
This module is a semantic checking layer above symbol-table/type-declaration machinery. It likely complements `M2Base` by handling cases where raw type-category checks are not enough, especially for complete parameter and expression rules.

## Risks
The dual role of "predicate plus optional diagnostic" can lead to inconsistent caller expectations if format strings are misused. Because the module assumes declarations are complete, using it too early in a pass would likely create false negatives or spurious diagnostics.

## Test/Build Signals
Useful signals are correct acceptance/rejection of var parameters, assignments with reason reporting enabled, and strict versus non-strict expression compatibility. Signature mismatches are unlikely, but behavioral regressions would show up in semantic test cases rather than parsing.
