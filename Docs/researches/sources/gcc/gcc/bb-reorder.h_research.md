# Research: sources/gcc/gcc/bb-reorder.h

## Purpose
`bb-reorder.h` is the small public interface for the RTL basic-block reordering subsystem. It exposes the target-specific state needed by `bb-reorder.cc` and declares helper functions used by other backend code to query jump-length information and emit text-section boundary notes.

## Important APIs/data structures
- `struct target_bb_reorder`
  - Currently contains `x_uncond_jump_length`, the cached length of an unconditional jump instruction for the active target.
- `default_target_bb_reorder`
  - Process-global default instance.
- `this_target_bb_reorder`
  - Per-target pointer when `SWITCHABLE_TARGET` is enabled; otherwise a macro alias to `&default_target_bb_reorder`.
- Declared APIs:
  - `int get_uncond_jump_length (void);`
  - `void insert_section_boundary_note (void);`

## Control flow
- This header does not implement algorithms. Its role in control flow is to provide declarations that let backend passes share state.
- In practice:
  - `get_uncond_jump_length` is called by block reordering and computed-goto duplication before heuristics that depend on branch size.
  - `insert_section_boundary_note` is invoked after hot/cold partitioning decisions have been materialized in block order so the RTL stream contains a section-switch marker.

## Dependencies
- The only direct dependency is the preprocessor environment that defines `SWITCHABLE_TARGET`.
- The types and functions declared here are implemented in `bb-reorder.cc` and depend there on GCC backend/RTL infrastructure.

## Integration points
- Target-switching code can redirect `this_target_bb_reorder` so per-target state is isolated.
- Other RTL/backend code can include this header without depending on the much larger implementation file.
- The header forms the ABI boundary between generic pass scheduling code and the block-reordering implementation.

## Risks
- The interface is intentionally narrow, so any future expansion of target-local reordering state must preserve the switchable-target behavior.
- `x_uncond_jump_length` is cached mutable state. If target conditions that affect jump length change without refreshing it, downstream heuristics could use stale values.
- Because the header exposes globals, misuse from unrelated backend code can create hidden ordering dependencies.

## Test/build signals
- The presence of `extern` declarations and the `SWITCHABLE_TARGET` split indicates this header is compiled as part of target-configurable backend code rather than standalone utilities.
- There are no selftests or assertions in the header; verification comes indirectly from successful linkage against `bb-reorder.cc` and from compiler tests that exercise branch shortening, block reordering, and hot/cold section emission.
