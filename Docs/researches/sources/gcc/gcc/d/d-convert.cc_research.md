# Research: sources/gcc/gcc/d/d-convert.cc

## Purpose
This file implements D-aware conversion semantics on top of GCC tree conversions. It handles truth-value conversion, explicit casts, implicit assignment/argument conversions, `va_list` decay edge cases, conditional-context lowering, and array-to-array reinterpretation rules that are specific to D rather than generic GCC.

## Important APIs/data structures
- `d_truthvalue_conversion(tree expr)`: converts arbitrary expressions to D boolean truth values while preserving D-specific behavior.
- `convert(tree type, tree expr)`: main scalar/backend conversion routine, with target invalid-conversion checks and many tree-shape cases.
- `d_convert(tree type, tree exp)`: prefers frontend-aware conversion via attached `TYPE_LANG_FRONTEND` metadata, falling back to plain `convert`.
- `convert_expr(tree exp, Type *etype, Type *totype)`: explicit cast logic between D frontend types.
- `convert_for_rvalue(tree expr, Type *etype, Type *totype)`: rvalue-focused conversion layer, especially for booleans and vector/array reinterpretations.
- `convert_for_assignment(Expression *expr, Type *totype, bool literalp)`: implicit conversion for initialization and assignment contexts.
- `convert_for_argument(Expression *expr, Parameter *arg)`: conversion for actual call arguments.
- `convert_for_condition(tree expr, Type *type)`: D truthiness for arrays, associative arrays, delegates, and `noreturn`.
- `d_array_convert(Expression *exp)` and `d_array_convert(Type *etype, Expression *exp)`: dynamic-array conversion helpers.
- Helpers `decl_with_nonnull_addr_p`, `d_build_truthvalue_op`, `is_valist_parameter_type`, and `check_valist_conversion`.

## Control flow
The file starts by defining truth-value normalization. `d_truthvalue_conversion()` rewrites comparisons, boolean operators, literals, addresses, complex values, rotates, narrowing conversions, and complex types into a canonical D boolean form, issuing address-always-true warnings where appropriate.

`convert()` is the backend-facing conversion engine. It validates target legality, reuses target hooks where available, strips no-op wrappers, handles arrays with equal domains specially, and otherwise performs tree-code-specific conversions across integers, reals, pointers, records, references, vectors, complexes, and aggregates.

Frontend-aware paths begin in `d_convert()`, which consults `TYPE_LANG_FRONTEND` metadata and dispatches to `convert_expr()`. `convert_expr()` implements D casting rules for delegates, structs, classes/interfaces, static arrays, dynamic arrays, associative arrays, pointers, `null`, `noreturn`, vectors, and imaginary/non-imaginary corner cases. Higher-level entry points then layer context-sensitive semantics on top: `convert_for_rvalue()` sanitizes booleans and vector-to-array reinterprets, `convert_for_assignment()` handles repeated element filling and zero-init shortcuts, `convert_for_argument()` enforces `ref`/lazy and `va_list` ABI rules, and `convert_for_condition()` encodes D truthiness for aggregate-like values.

## Dependencies
- DMD semantic types and expressions from `dmd/aggregate.h`, `dmd/declaration.h`, `dmd/expression.h`, and `dmd/mtype.h`.
- GCC conversion and diagnostic machinery from `tree.h`, `fold-const.h`, `convert.h`, `target.h`, `stor-layout.h`, and `langhooks.h`.
- Local helpers from `d-tree.h`, especially `build_expr`, `build_ctype`, `build_delegate_cst`, array accessors, address builders, and `parameter_type`.

## Integration points
- Used broadly by call lowering in `d-codegen.cc`, expression emitters, assignment lowering, and conditional generation.
- Depends on frontend type attachments created elsewhere; `TYPE_LANG_FRONTEND` being present changes behavior materially.
- Participates in warning/error reporting for cast-result diagnostics and `va_list` misuse.

## Risks
- D and GCC have different type systems; this file contains many reinterpret and size-based rules that can miscompile if frontend semantic assumptions drift.
- Several branches rely on frontend prevalidation and use `gcc_unreachable()` if supposedly-impossible cases appear.
- `va_list` handling is target-sensitive and fragile because D may model it as static arrays while the ABI passes pointers.
- Boolean sanitization from union fields and array/vector reinterpret logic are subtle and easy to regress without focused tests.

## Test/build signals
- Implicit/explicit cast tests, `ref` argument passing, `va_list` diagnostics, and array/vector reinterpret tests directly exercise this file.
- Warning emissions such as `-Waddress` and `-Wcast-result` originate here for some cases.
- Successful lowering of conditionals on arrays, delegates, and associative arrays is a strong semantic signal that D-specific truthiness is intact.
