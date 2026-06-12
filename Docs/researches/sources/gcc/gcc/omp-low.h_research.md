# Research: sources/gcc/gcc/omp-low.h

## Purpose
`omp-low.h` is a narrow interface header for GCC's OpenMP lowering stage. It does not implement lowering itself; it exposes a small set of helpers that other middle-end OpenMP/OpenACC passes can call when they need reduction initialization, synthetic member access support, or combined-loop detection during GIMPLE walking.

## Important APIs/Data Structures
- `tree omp_reduction_init_op (location_t, enum tree_code, tree)`: builds a reduction initializer for a specific reduction operator and operand type.
- `tree omp_reduction_init (tree, tree)`: higher-level reduction initialization entry point, likely wrapping clause/type-specific setup.
- `tree omp_member_access_dummy_var (tree)`: returns a dummy variable used to model or legalize member access during OpenMP lowering.
- `tree omp_find_combined_for (gimple_stmt_iterator *gsi_p, bool *handled_ops_p, struct walk_stmt_info *wi)`: statement-walk callback for recognizing combined `for` constructs in a GIMPLE stream.
- No new structs or enums are defined here; the header depends on core GCC IR types such as `tree`, `location_t`, `gimple_stmt_iterator`, and `walk_stmt_info`.

## Control Flow
- There is no executable control flow in this header.
- The practical flow is inversion-of-control: other passes include this header, then call or register these helpers while traversing GIMPLE or lowering OpenMP constructs.
- `omp_find_combined_for` is the most obviously callback-shaped API, intended to participate in `walk_gimple_seq` / `walk_gimple_stmt` style traversals.

## Dependencies
- Relies on GCC middle-end foundational types declared elsewhere: `tree`, `location_t`, `enum tree_code`, `gimple_stmt_iterator`, and `walk_stmt_info`.
- The implementation side necessarily depends on OpenMP lowering internals in the corresponding source files, but this header intentionally hides those details.

## Integration Points
- Included by OpenMP/OpenACC passes that need lowering utilities without importing a larger lowering implementation surface.
- In this subset, `omp-oacc-neuter-broadcast.cc` includes `omp-low.h`, indicating that OpenACC worker neutering shares some OpenMP lowering helpers.
- The reduction helpers connect this header to clause lowering and reduction materialization elsewhere in GCC's OpenMP pipeline.

## Risks
- The interface is small but type-dense; misuse is easy because `tree`-typed parameters encode many invariants that are not documented in the header itself.
- `omp_find_combined_for` exposes walker-state mutation through `handled_ops_p` and `walk_stmt_info`, so callers need to respect GCC's statement-walking conventions.
- Because this header provides declarations only, interface drift between declarations and implementations would surface late at build time.

## Test/Build Signals
- Build signal: this header is protected by `#ifndef GCC_OMP_LOW_H` and should compile anywhere the referenced GCC IR types are visible.
- Integration signal: successful compilation of passes including this header, such as [`sources/gcc/gcc/omp-oacc-neuter-broadcast.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/omp-oacc-neuter-broadcast.cc), confirms declaration compatibility.
- There are no self-tests or assertions in the header itself; correctness is exercised indirectly through OpenMP/OpenACC lowering and pass pipeline builds.
