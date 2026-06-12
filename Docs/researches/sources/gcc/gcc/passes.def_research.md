# Research: sources/gcc/gcc/passes.def

## Purpose

`passes.def` is GCC’s declarative optimization-pipeline specification. It does not contain executable pass-manager code; instead it lists pass ordering, top-level queues, nested subpass structure, and pass-parameter wiring in a syntax intentionally kept simple so `gen-pass-instances.awk` can transform it into `pass-instances.def`. That generated file is then consumed by `pass_manager.h` and `passes.cc` to declare pass-instance fields and construct the concrete pass tree.

## Important APIs and Data Structures

- Structural macros define the schedule:
  - `INSERT_PASSES_AFTER (list_root)` begins one of the five top-level lists.
  - `TERMINATE_PASS_LIST (list_root)` closes that list.
  - `NEXT_PASS (pass_name)` adds a pass instance.
  - `NEXT_PASS (pass_name, arg...)` or its generated variants encode boolean constructor-time pass parameters via `set_pass_param`.
  - `PUSH_INSERT_PASSES_WITHIN (pass_name)` / `POP_INSERT_PASSES()` declare nested subpass lists under a parent pass instance.
- The file defines the ordering of:
  - lowering passes,
  - small IPA passes,
  - regular IPA passes,
  - late IPA passes,
  - the main per-function post-IPA pipeline through GIMPLE lowering, optimization, expansion, RTL, reload/postreload, and final code emission.
- Comments embedded beside entries document semantic constraints, such as “must run before loop unrolling”, “must immediately follow pass_if_conversion”, or why a cleanup appears before a warning pass.

## Control Flow

The control flow here is declarative rather than executable. The file starts by populating `all_lowering_passes`, then `all_small_ipa_passes`, `all_regular_ipa_passes`, `all_late_ipa_passes`, and finally `all_passes`. Nested `PUSH_INSERT_PASSES_WITHIN` blocks create hierarchical pass groups such as:

- early SSA-building and local optimization subpipelines inside small IPA setup,
- `pass_all_early_optimizations`,
- the main `pass_all_optimizations` GIMPLE optimization tree,
- loop-specific subpipelines under `pass_tree_loop`,
- the `-Og` variant under `pass_all_optimizations_g`,
- transactional memory setup,
- RTL subpipelines under `pass_rest_of_compilation`,
- postreload passes under `pass_postreload`,
- late code-generation passes under `pass_late_compilation`.

When `passes.cc` includes the generated `pass-instances.def`, those declarations become actual `opt_pass` objects and subpass links in the order described here.

## Dependencies

- Depends on `gen-pass-instances.awk` understanding its restricted syntax; the header comment explicitly warns that deviations must be verified against generated output.
- Semantically depends on all `make_pass_*` factories and pass classes referenced by name existing elsewhere in GCC.
- Consumed indirectly by `pass_manager.h` and `passes.cc` via the generated `pass-instances.def`.

## Integration Points

- This file is the single authoritative schedule definition for GCC’s built-in pass pipeline.
- Backend and plugin developers often reason about insertion points by pass names originating here.
- The comments serve as embedded scheduling rationale for dependencies between optimization, diagnostics, alias rebuilding, profiling, loop processing, vectorization, and RTL lowering stages.
- The `NEXT_PASS` calls with boolean arguments are integrated with pass implementations that override `set_pass_param`.

## Risks

- Because the file is parser-sensitive, even stylistic edits can break generation. The warning about `gen-pass-instances.awk` is a strong signal that syntax flexibility is intentionally limited.
- Ordering bugs here are global. Moving one pass can change IR properties, warning behavior, profiling consistency, vectorization legality, or RTL assumptions much later in compilation.
- Many comments describe hidden contracts, for example:
  - some passes must precede alias rebuilding or warning passes,
  - some loop/vector passes must be adjacent,
  - some cleanups are relied on to suppress false positives.
  Ignoring those comments is likely to introduce regressions even if the build still succeeds.
- Duplicate pass instances depend on stable naming and instance numbering. Adding or removing repeated passes affects dump names, plugin references, and tests that target specific pipeline locations.

## Test/Build Signals

- The immediate build signal is successful regeneration and inclusion of `pass-instances.def`; any generator mismatch can surface as compile errors or malformed pass trees.
- Many GCC tests implicitly validate this file through pass ordering expectations, dump sequences, optimization results, and warning behavior.
- Dump outputs and `-fdump-passes` style introspection are practical validation tools after changing this file, because they show whether the intended hierarchy and instance ordering materialized correctly.
