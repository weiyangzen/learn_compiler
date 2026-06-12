# Research: sources/gcc/gcc/langhooks.h

## Purpose
`langhooks.h` declares GCC's language hook ABI: the nested structures, callback signatures, feature flags, and helper entry points through which front ends customize language-independent compiler behavior.

## Important APIs/Data Structures
- `lang_print_tree_hook` is the shared print-hook function pointer type.
- `enum classify_record` defines debugger-oriented record categories.
- Nested hook groups partition responsibilities:
  - `struct lang_hooks_for_tree_inlining`
  - `struct lang_hooks_for_tree_dump`
  - `struct lang_hooks_for_types`
  - `struct lang_hooks_for_decls`
  - `struct lang_hooks_for_lto`
- `struct lang_hooks` is the full top-level dispatch table. It includes:
  - front-end identity and lifecycle hooks,
  - option and preprocessing hooks,
  - diagnostics hooks,
  - declaration/type hooks,
  - gimplification hooks,
  - builtin and exception hooks,
  - OpenMP and LTO hooks,
  - assorted booleans describing language semantics.
- Declares the global `extern struct lang_hooks lang_hooks`.
- Declares shared helper functions such as `add_builtin_function`, `add_builtin_function_ext_scope`, `simulate_builtin_function_decl`, `add_builtin_type`, and language-name predicate helpers.

## Control Flow
- The header itself is declarative, but the structure layout defines GCC's runtime dispatch flow:
  - language-independent code consults `lang_hooks` instead of hard-coding front-end behavior;
  - nested substructures let related hooks be passed around as cohesive groups;
  - many callback signatures return fallback/null/error values, which allows the middle end to probe optional language behavior.
- The long `lang_hooks` struct ordering is significant because `langhooks-def.h` initializes it positionally.

## Dependencies
- Relies on many GCC core types being visible, including `tree`, `const_tree`, `location_t`, `gimple`, `gimple_seq`, `machine_mode`, `fixed_point_type_info`, and diagnostics classes.
- Forward-declares some types locally, but overall this header is tightly coupled to GCC's tree and front-end infrastructure.

## Integration Points
- `langhooks-def.h` provides the default macro initializer corresponding to this exact structure layout.
- `langhooks.cc` provides default implementations for many of the declared callbacks.
- Every language front end exposes its own instantiated `lang_hooks` object based on this contract.
- The declared helper functions are shared service routines used by front ends and target-specific builtin registration paths.

## Risks
- This is a high-coupling ABI-like header inside GCC: changing field order, signatures, or semantics ripples across all front ends and the default initializer macros.
- The surface area is large, spanning diagnostics, parsing, trees, OpenMP, LTO, EH, and builtins, so accidental semantic mismatch is easy when evolving one area in isolation.
- Optional hooks often use null pointers or sentinel returns, so callers must respect each hook's contract carefully.

## Test/Build Signals
- Strong compile-time checking comes from the function-pointer signatures and from the positional initializer in `langhooks-def.h`.
- Practical validation comes from building multiple front ends against the same header; this file is shared infrastructure rather than a locally testable unit.
