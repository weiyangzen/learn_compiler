# Research: sources/gcc/gcc/algol68/a68-low-units.cc

## Purpose
This file lowers the expression-level and unit-level Algol 68 constructs into GCC GENERIC. It covers identifiers, denotations, nil/skip/empty, identity relations, logic short-circuit pseudo-operators, slicing, selection, formulas, assignation, generators, calls, routine texts, formal holes, and the generic `UNIT` wrapper.

## Important APIs/Data Structures
Identifier lowering is handled by `a68_lower_identifier`, which can lazily synthesize declarations and cache them in `TAX_TREE_DECL`.
Literal handling is concentrated in `a68_lower_denotation` and `a68_lower_string_denotation`.
Slicing and trimming are implemented by `a68_lower_slice` with private traversal helpers `lower_subscript_for_indexes` and `lower_subscript_for_trimmers`.
Selection is handled by `a68_lower_selection`, including the special case of selecting a field from a multiple of structs.
Operator/call/routine entry points include `a68_lower_formula`, `a68_lower_monadic_formula`, `a68_lower_call`, and `a68_lower_routine_text`.
Assignment and allocation hooks are `a68_lower_assignation` and `a68_lower_generator`.

## Control Flow
Many entry points are thin wrappers around `a68_lower_tree(SUB(p), ctx)`, but several paths are substantial.
Identifier lowering first checks for a standard-prelude lowerer, otherwise reuses or synthesizes the declaration implied by symbol-table metadata and returns either the decl or its address.
Denotation lowering branches by mode family and performs range/overflow validation for numerics and escape processing for CHAR/STRING literals.
Slice lowering splits into two modes: pure indexing returns an element via collected indexes, while trimming synthesizes a new descriptor and updates bounds, strides, and element pointers incrementally.
Routine text lowering has two distinct contexts: binding directly to a defining identifier or creating an anonymous function and returning its address.

## Dependencies
This file is one of the heaviest integration points in the front end. It depends on declaration builders and deep-copy/reference helpers from `a68-low.cc`, range management from `a68-low-ranges.cc`, string helpers from `a68-low-strings.cc`, parser/type metadata in `TAX`, `MOIF`, and `MOID`, plus many other lowering modules through `a68_lower_tree`.

## Integration Points
The top-level dispatcher in `a68-low.cc` routes most user-visible expression constructs into this file.
Routine texts connect directly to function-range management and cgraph finalization.
Predefined operators are intercepted through per-token lowerers, while user-defined operators and procedures become indirect calls built here.

## Risks
The file combines many semantic domains, so subtle bugs at declaration synthesis, slicing semantics, or routine context handling can surface far from their origin.
Several paths rely on parser-inserted coercions and symbol-table annotations being correct; when those contracts drift, the file tends to `gcc_assert` or `gcc_unreachable` rather than recover.
The selection/slicing code also depends on descriptor layout and field ordering matching the generated GCC types exactly.

## Test/Build Signals
There are local overflow checks and explicit diagnostics for oversized integer denotations.
Build/runtime confidence comes from successful lowering of literals, rows, field selection, nested routines, and calls, plus correct behavior of generated slice and trim code under bounds-checking options.

