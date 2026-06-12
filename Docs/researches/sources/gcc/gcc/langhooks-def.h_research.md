# Research: sources/gcc/gcc/langhooks-def.h

## Purpose
`langhooks-def.h` defines the default macro-level initializer for GCC's global `lang_hooks` structure. Front ends include this file, override selected macros, and then instantiate a language-specific hook table without having to spell out every callback and flag.

## Important APIs/Data Structures
- Declares default hook functions implemented in `langhooks.cc`, such as `lhd_do_nothing`, `lhd_post_options`, `lhd_get_alias_set`, `lhd_print_error_function`, OpenMP helpers, LTO section hooks, and many type/decl utilities.
- Defines macro defaults for individual hook fields, for example:
  - `LANG_HOOKS_NAME`
  - `LANG_HOOKS_INIT`
  - `LANG_HOOKS_PARSE_FILE`
  - `LANG_HOOKS_GIMPLIFY_EXPR`
  - `LANG_HOOKS_SET_DECL_ASSEMBLER_NAME`
  - `LANG_HOOKS_FINALIZE_EARLY_DEBUG`
- Groups hook fields into initializer substructures:
  - `LANG_HOOKS_TREE_INLINING_INITIALIZER`
  - `LANG_HOOKS_TREE_DUMP_INITIALIZER`
  - `LANG_HOOKS_FOR_TYPES_INITIALIZER`
  - `LANG_HOOKS_DECLS`
  - `LANG_HOOKS_LTO`
- `LANG_HOOKS_INITIALIZER` expands to the full `struct lang_hooks` initializer in the exact order declared by `langhooks.h`.

## Control Flow
- This file has no runtime control flow; its main control logic is preprocessor-driven composition.
- The intended inclusion pattern is:
  - include this header to get all defaults,
  - override selected `LANG_HOOKS_*` macros in a front end,
  - use `LANG_HOOKS_INITIALIZER` to instantiate that front end's `lang_hooks`.
- The comment explicitly warns against guarding defaults with `#ifdef`, because the file is supposed to provide a complete baseline that front ends selectively override after inclusion.

## Dependencies
- Includes `hooks.h` and forward-declares types referenced by hook signatures, such as `diagnostics::diagnostic_info` and `substring_loc`.
- Its macro set must remain synchronized with the field layout in `langhooks.h` and with default implementations in `langhooks.cc`.

## Integration Points
- Every GCC front end that uses `struct lang_hooks` depends on this file for baseline defaults.
- The macros bridge declaration order in `langhooks.h` to implementation symbols in `langhooks.cc`.
- The final macro initializer includes type hooks, declaration hooks, OpenMP hooks, LTO hooks, diagnostics hooks, and parser lifecycle hooks, so it is a central integration contract between language front ends and the language-independent middle end.

## Risks
- Ordering is brittle: adding, removing, or reordering fields in `langhooks.h` requires parallel updates here or front ends will get broken or misinitialized hook tables.
- Macro indirection reduces duplication but makes debugging harder because the final hook value may come from layered overrides spread across front-end sources.
- Some defaults intentionally crash or return null in unsupported contexts, so front ends must override required hooks instead of assuming the defaults are always safe.

## Test/Build Signals
- There are no runtime tests here, but build-time correctness is strong: a mismatch between `LANG_HOOKS_INITIALIZER` and `struct lang_hooks` layout should fail compilation.
- The comment near the end explicitly flags synchronization obligations with both `langhooks.h` and `langhooks.cc`, which is a maintenance signal for reviewers.
