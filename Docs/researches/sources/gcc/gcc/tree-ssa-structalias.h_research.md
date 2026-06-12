# Research: sources/gcc/gcc/tree-ssa-structalias.h

## Purpose

`tree-ssa-structalias.h` declares the internal interface for GCC's tree-based points-to analyzer. It defines the constraint language, variable metadata, global analyzer state, and exported helper routines used by the structalias implementation and by adjacent alias-analysis code. The file is explicitly internal; outward-facing declarations live elsewhere.

## Important APIs and Data Structures

- Namespace and modes:
  - All declarations live in `namespace pointer_analysis`.
  - `use_field_sensitive` toggles field-sensitive modeling.
  - `in_ipa_mode` marks interprocedural points-to analysis mode.
- Constraint vocabulary:
  - `enum constraint_expr_type { SCALAR, DEREF, ADDRESSOF }`
  - Special variable IDs: `nothing_id`, `anything_id`, `string_id`, `escaped_id`, `nonlocal_id`, `escaped_return_id`, `storedanything_id`, `integer_id`
  - IPA function-info offsets: `fi_clobbers`, `fi_uses`, `fi_static_chain`, `fi_result`, `fi_parm_base`
  - `UNKNOWN_OFFSET` denotes an unknown bit offset.
- Core data structures:
  - `struct constraint_expr` describes one set-valued operand with `type`, `var`, and `offset`.
  - `struct constraint` pairs `lhs` and `rhs` expressions to form an inclusion constraint.
  - `struct variable_info` stores the analyzer's node metadata: flags for artificial/special/heap/global/function-info status, field linkage (`next`, `head`), size/offset/fullsize, associated `tree decl`, and the current/old points-to bitmaps.
  - `struct constraint_stats` accumulates solver statistics such as variable counts, iterations, and edge totals.
- Shared global state:
  - `bitmap_obstack pta_obstack`, `oldpta_obstack`
  - `vec<varinfo_t> varmap`
  - `vec<constraint_t> constraints`
  - `unsigned int *var_rep`
  - `struct constraint_stats stats`
- Exported helpers:
  - inline accessors `get_varinfo()` and `vi_next()`
  - field lookup helpers `first_vi_for_offset()` and `first_or_preceding_vi_for_offset()`
  - call-effect helper `determine_global_memory_access()`
  - partition query `fndecl_maybe_in_other_partition()`
  - allocator/debug routines `new_var_info()`, `dump_constraint()`, `dump_constraints()`, `dump_solution_for_var()`, `dump_sa_stats()`, `dump_sa_points_to_info()`, `dump_varinfo()`, `dump_varmap()`, plus debug wrappers.

## Control Flow

- This header is declarative; it does not execute analysis itself.
- It defines the model the implementation follows:
  - program objects and fields become `variable_info` nodes in `varmap`;
  - IR facts are translated into `constraint` objects over `constraint_expr` values;
  - solving produces representative mappings in `var_rep` and points-to bitmaps in each variable node.
- Consumers use the lookup helpers to navigate field-sensitive subvariables and use the dump/debug entry points to inspect solver state.
- The presence of both normal and IPA-specific IDs and flags shows that the same core data model is reused for intraprocedural and interprocedural points-to computation.

## Dependencies

- The header depends on GCC internal types used directly in declarations:
  - `tree`
  - `gcall`
  - `bitmap`
  - `bitmap_obstack`
  - `vec`
  - `FILE`
- It assumes GCC hash/bitmap/vector infrastructure and the alias pipeline declared externally in `tree-ssa-alias.h`.
- The note at the top explicitly positions this file as the internal companion to the outward-facing alias interface.

## Integration Points

- Included by `tree-ssa-structalias.cc`, which allocates and populates `varmap`, `constraints`, and final points-to results using these contracts.
- Serves as the internal bridge from the structalias solver to other alias-analysis code that needs to inspect varinfos, field offsets, call memory behavior, or debug dumps.
- The IPA-specific constants and flags allow the same interface to support both function-local alias rebuilding and whole-program PTA passes.

## Risks

- The interface exposes a large amount of mutable global solver state. Callers must respect initialization and teardown ordering or risk using stale `varmap`, `constraints`, or `var_rep` content.
- `variable_info` packs many semantic flags into one structure; misinterpreting `is_global_var`, `is_fn_info`, `is_full_var`, or `address_taken` can produce incorrect alias assumptions.
- Offset handling is bit-based and uses `UNKNOWN_OFFSET` as a sentinel. Mixing concrete and unknown offsets incorrectly would undermine field-sensitive precision or soundness.
- The header deliberately exposes internal debug and allocation functions, so accidental use outside the intended analysis pipeline would couple unrelated code to unstable internals.

## Test/Build Signals

- Compile-time consistency with `tree-ssa-structalias.cc` is the primary build signal because nearly every declaration here has a corresponding definition or consumer there.
- Dump/debug entry points provide the main runtime visibility:
  - `dump_sa_stats`
  - `dump_sa_points_to_info`
  - `dump_varmap`
  - `dump_constraint`
- Since the file is internal and stateful, regressions usually show up through alias rebuild dumps, PTA statistics, or mismatches in downstream alias queries rather than standalone tests of this header.
