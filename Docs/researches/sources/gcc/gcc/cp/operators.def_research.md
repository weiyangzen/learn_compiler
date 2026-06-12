# Research: sources/gcc/gcc/cp/operators.def

## Purpose
`operators.def` is the canonical operator definition table for the GCC C++ front end. It enumerates overloadable and non-overloadable C++ operators, associates each with a `tree_code`, ABI mangling token, operator-property flags, and optional `std::meta::operators` name, and is designed to be re-included under caller-defined macros to generate front-end tables and logic consistently.

## Important APIs/data structures
- Primary macro contract:
  - `DEF_OPERATOR(NAME, CODE, MANGLING, FLAGS, META_NAME)`: caller-supplied expansion hook used to materialize enum entries, lookup tables, mangling maps, or property descriptors.
  - `DEF_ASSN_OPERATOR(NAME, CODE, MANGLING, META)`: local helper macro that forwards assignment operators to `DEF_OPERATOR` with `OVL_OP_FLAG_BINARY`.
- Data encoded per entry:
  - `NAME`: source-language spelling without the leading `operator`.
  - `CODE`: GCC `tree_code` used by parser/semantic layers.
  - `MANGLING`: Itanium ABI-style mangling fragment.
  - `FLAGS`: `ovl_op_flags` bits such as `OVL_OP_FLAG_UNARY`, `OVL_OP_FLAG_BINARY`, `OVL_OP_FLAG_ALLOC`, `OVL_OP_FLAG_DELETE`, `OVL_OP_FLAG_VEC`.
  - `META_NAME`: optional reflection-facing operator enumerator stem.
- Operator categories encoded by file order:
  - Allocation/deallocation operators (`new`, `new []`, `delete`, `delete []`).
  - Unary operators.
  - Extension unary operators (`alignof`, `__imag__`, `__real__`).
  - Binary operators, including arithmetic, bitwise, comparisons, logical operators, comma, member access, subscripting, and postfix increment/decrement.
  - Miscellaneous non-overloadable syntax operators (`?:`, `()`).
  - Mangling-only pseudo-operators for cast expressions, scope reference, and fold-expression forms.
  - Assignment operators after an optional `OPERATOR_TRANSITION`.

## Control flow
1. A consumer defines `DEF_OPERATOR` and optionally `DEF_ASSN_OPERATOR` or `OPERATOR_TRANSITION`, then includes this file.
2. The preprocessor expands each `DEF_OPERATOR` invocation in strict source order, allowing the includer to build a table or execute compile-time code generation patterns.
3. If `OPERATOR_TRANSITION` is defined, the file emits it exactly once between the general operator list and assignment operators, giving includers a hook to separate phases or sentinel values.
4. The file undefines `DEF_ASSN_OPERATOR` and `DEF_OPERATOR` at the end so subsequent includes must opt in explicitly.

## Dependencies
- Depends on includers to provide `DEF_OPERATOR`; the file itself is intentionally data-only and does not compile meaningfully in isolation.
- Uses GCC tree codes such as `PLUS_EXPR`, `CALL_EXPR`, `SPACESHIP_EXPR`, `UNARY_LEFT_FOLD_EXPR`, and `NOP_EXPR`, which are declared in GCC core tree definitions.
- Uses `ovl_op_flags` bit names from the C++ overload machinery.
- The comments explicitly mention consumers like `grok_op_properties` and `defaultable_fn_check`, which rely on the exact ordering semantics encoded here.

## Integration points
- Parser and semantic-analysis code include this file to derive consistent operator metadata rather than duplicating spelling, mangling, and arity information manually.
- Name mangling logic uses the `MANGLING` tokens to encode operator function names under the ABI.
- Overload resolution/property code uses `FLAGS` to distinguish unary, binary, allocation, delete, vector, and assignment forms.
- Reflection or metaprogramming support can use `META_NAME` to map operator syntax to `std::meta::operators` enumerators when available.
- Ordering-sensitive consumers depend on unary forms appearing before matching binary forms and assignment operators appearing after `OPERATOR_TRANSITION`.

## Risks
- This file is effectively a single source of truth; changing order, mangling strings, or flags can create front-end semantic regressions or ABI breakage across all consumers.
- Because the structure is macro-driven, errors can be opaque: a malformed consumer macro or a new entry with inconsistent flags may compile but generate incorrect tables.
- Several operators share the same `tree_code` between normal and assignment forms, so downstream code must use context and flags rather than assuming a one-to-one mapping.
- Mangling-only pseudo-operators have `NAME == NULL`; consumers that assume printable operator spellings can crash or misreport diagnostics.

## Test/build signals
- ABI and mangling test suites would catch many regressions here because operator mangling fragments are encoded directly in this table.
- Operator overloading, parser, and defaulted-comparison tests are also sensitive, especially because comments document order dependencies for `grok_op_properties` and `defaultable_fn_check`.
- The presence of newer operators such as `co_await` and `<=>` indicates active coverage pressure from modern C++ language-version tests.

