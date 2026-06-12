# Research: sources/gcc/gcc/rtlanal.h

## Purpose
`rtlanal.h` defines the typed interface for one subset of GCC RTL analysis facilities: object-reference summaries, growable storage wrappers for those summaries, and a few vector/subreg helper declarations. It complements `rtl.h`, which still declares many historically older `rtlanal.cc` entry points.

## Important APIs/Data Structures
- `MEM_REGNO` is a sentinel register number representing variable memory, allowing mixed register/memory tracking arrays to use `regno + 1` indexing.
- Namespace `rtx_obj_flags` defines the bitmask contract for `rtx_obj_reference`, including read/write, clobber, autoincrement, multi-register, MEM-address context, SUBREG context, and note-origin flags. `STICKY_FLAGS` currently preserves `IN_NOTE` through subwalks.
- `class rtx_obj_reference` is the atomic fact record for one register or memory reference. It stores `regno`, `flags`, `mode`, and `multireg_offset`, and provides convenience predicates like `is_reg`, `is_mem`, `is_read`, `is_write`, `is_clobber`, `in_address`, and `in_note`.
- `class rtx_properties` is the main summary container. It exposes `try_to_add_reg`, `try_to_add_dest`, `try_to_add_src`, `try_to_add_pattern`, `try_to_add_note`, `try_to_add_insn`, `refs`, `num_refs`, and `has_side_effects`, while carrying raw storage pointers `ref_begin`, `ref_iter`, and `ref_end`.
- `template<class Base> class growing_rtx_properties` wraps any `rtx_properties`-derived backing store with retry-on-grow semantics via `repeat`, then offers guaranteed-success wrappers `add_dest`, `add_src`, `add_pattern`, `add_note`, and `add_insn`.
- `vec_rtx_properties_base` provides a stack-first storage policy with 32 inline `rtx_obj_reference` slots plus a `grow` hook; alias `vec_rtx_properties` is the normal temporary-use type.
- Public declarations `vec_series_highpart_p`, `vec_series_lowpart_p`, and `contains_paradoxical_subreg_p` expose helpers implemented in `rtlanal.cc`.

## Control Flow
- Construction of `rtx_properties` zeroes storage pointers and side-effect flags; callers must supply or inherit backing storage before recording references.
- `try_to_add_note` is an inline specialization that delegates to `try_to_add_src` while marking `IN_NOTE`.
- `has_side_effects` compresses the tracked state down to the same coarse notion used by `side_effects_p`, minus combine-specific clobber exceptions.
- `growing_rtx_properties::repeat` snapshots the current reference count, runs an insertion lambda, and if the insertion exhausted capacity it calls `grow(count)` and retries. This design keeps the common case branch-free inside `rtx_properties` itself.
- `vec_rtx_properties_base` initializes all storage pointers to the embedded array and frees heap storage in the destructor only if growth moved the backing store off-stack.

## Dependencies
- Depends on core GCC types already visible through includers, especially `machine_mode`, `rtx`, `const_rtx`, `rtx_insn`, `iterator_range`, and allocation helpers like `free`.
- Includes no heavy backend headers itself beyond what transitively reaches it, which keeps it suitable as a lightweight analysis interface.
- Template aliasing relies on the implementation of `grow` in `rtlanal.cc` for `vec_rtx_properties_base`.

## Integration Points
- Passes that need instruction use/def summaries instantiate `vec_rtx_properties` and iterate `refs()` to drive dependency analysis, hazard tracking, or register/memory conflict reasoning.
- The `rtx_obj_flags` contract is the bridge between raw RTL patterns and downstream consumers that need to distinguish data reads, writes, clobbers, note-only references, and address-only references.
- `vec_series_highpart_p`, `vec_series_lowpart_p`, and `contains_paradoxical_subreg_p` provide targeted declarations for vector lowering and subreg-safety logic elsewhere in the backend.

## Risks
- This header intentionally exposes raw pointer members for storage management. Misuse by a new backing class can corrupt recorded references or leak allocations.
- Because many older `rtlanal` APIs still live in `rtl.h`, users can miss this header and duplicate concepts inconsistently.
- The fixed inline capacity in `vec_rtx_properties_base` is a performance heuristic; unusually large instruction patterns trigger a second collection pass through `repeat`, so consumers should not assume single-pass behavior.

## Test/Build Signals
- Inline APIs are exercised whenever GCC code constructs `vec_rtx_properties`; template or signature breakage will surface at compile time across many backend users.
- The design comments emphasize that the stack-allocated fast path is performance-sensitive, indicating this interface exists because ordinary GCC workloads hit it frequently.
