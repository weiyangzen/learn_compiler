# Research: sources/gcc/gcc/config/aarch64/aarch64-simd-builtins.def

## Purpose
This large definition file enumerates AArch64 AdvSIMD builtin operations, mapping intrinsic families onto machine-description patterns, operand type templates, and builtin attribute classes.

## Important APIs/data structures
- Entries are macro-driven through forms like `BUILTIN_*` and `VAR1`, with four conceptual fields documented at the top: intrinsic type template, name stem, pattern-code mapping style, and builtin flag/attribute group.
- The visible content covers loads/stores of vector structures, arithmetic, saturating operations, widening/narrowing ops, lane forms, multiply-accumulate families, dot products, complex arithmetic, shifts, reductions, and many more.
- Iterator-style macro names such as `BUILTIN_VDQ_BHSI`, `BUILTIN_VQN`, and `BUILTIN_VALLDIF` encode operand-shape expansion across machine modes.
- Comments frequently document the target RTL pattern each group is expected to map onto, e.g. `aarch64_ld1x2<vstruct_elt>` or `aarch64_<sur>qshl<u>_n<mode>`.

## Control flow
- The file itself is declarative. It is repeatedly included by builtin-generation code with macros bound to table-building actions.
- The numeric pattern selector field tells the generator how to construct the underlying `CODE_FOR_*` name.
- Structured comments organize groups by machine-description family, making the file effectively a manifest that ties ACLE-style builtin naming to backend RTL patterns.

## Dependencies
- Depends on a large external macro framework that defines all `BUILTIN_*` forms and interprets the type and flag categories.
- Relies on machine modes from `aarch64-modes.def`, builtin types from companion `.def` files, and RTL pattern names from the AArch64 machine description.

## Integration points
- This file is one of the main bridges between the C/C++ intrinsic surface and the AArch64 machine description.
- Builtin availability and code generation depend on alignment between these entries, the type-definition files, and the actual `CODE_FOR_*` patterns.
- Many operations here correspond to vectorizer- or frontend-visible intrinsics and therefore interact with tests across parsing, overload resolution, and code emission.

## Risks
- It is easy for naming drift between builtin entries and machine-description pattern names to create compile-time or runtime codegen failures.
- Because macros expand across many modes, a single mistaken iterator choice can misdeclare a large builtin family.
- The file’s size and density make it high-risk for copy/paste errors, especially in lane/high/2-suffixed variants.

## Test/build signals
- The top comment explicitly documents the mapping contract to `CODE_FOR_*` names, which is a strong build-time correctness signal.
- Intrinsic tests and pattern-recognition compile coverage are essential because the file has no local executable assertions.
- Comment-to-pattern alignment suggests maintainers use machine-description parity as a primary review criterion.
