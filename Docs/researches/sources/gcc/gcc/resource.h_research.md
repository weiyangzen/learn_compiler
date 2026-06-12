# Research: sources/gcc/gcc/resource.h

## Purpose
`resource.h` declares the resource-accounting interface used by late RTL passes, especially delay-slot reorganization. It defines the compact `resources` summary structure and the functions that classify RTL reads/writes or reconstruct liveness at targets.

## Important APIs/Data Structures
- `struct resources`
  - `char memory`: whether memory is read or written.
  - `char volatil`: whether volatile memory or volatile-like effects are involved.
  - `char cc`: whether condition codes are written or needed.
  - `HARD_REG_SET regs`: the hard registers referenced or clobbered.
- `CLEAR_RESOURCE(RES)`: macro that zeros the scalar flags and clears `regs`.
- `enum mark_resource_type`
  - `MARK_SRC_DEST`
  - `MARK_SRC_DEST_CALL`
  These select whether call-side effects should be included when marking written resources.
- Exported functions:
  - `mark_target_live_regs`
  - `mark_set_resources`
  - `mark_referenced_resources`
  - `clear_hashed_info_for_insn`
  - `clear_hashed_info_until_next_barrier`
  - `incr_ticks_for_insn`
  - `mark_end_of_function_resources`
  - `init_resource_info`
  - `free_resource_info`

## Control Flow
This header does not implement algorithms, but it defines the lifecycle expected by callers. A typical consumer initializes state with `init_resource_info`, queries resource reads/writes and target liveness during code motion, invalidates cached results with the `clear_*` or `incr_ticks_*` hooks when needed, optionally extends end-of-function requirements, and then releases state with `free_resource_info`.

The `mark_resource_type` enum also encodes an important control-flow distinction for the implementation: some callers want only explicit RTL writes, while others need implicit call clobbers folded in.

## Dependencies
- Requires RTL definitions and `HARD_REG_SET`; callers effectively need GCC core RTL headers in scope before using the declarations.
- The public API is implemented in `resource.cc`.
- Consumers are mainly late backend passes such as `reorg.cc`.

## Integration Points
- Serves as the narrow contract between delay-slot scheduling and the lower-level resource/liveness engine.
- Exposes invalidation hooks that let mutation-heavy passes keep cached target-liveness data coherent without rebuilding global analyses.
- Encodes a hard-register-centric view of resource usage, matching the post-RA stage where these APIs are most relevant.

## Risks
- The interface is simple but low-level. Callers must respect initialization and invalidation discipline or they will consume stale cached liveness.
- `struct resources` tracks only coarse properties plus hard-register sets; passes requiring finer-grained alias or pseudo-register reasoning need other analyses.
- `CLEAR_RESOURCE` is a macro rather than an inline function, so misuse with side-effectful arguments would be dangerous.

## Test/Build Signals
- Build integration is the presence of a standalone header guard and exported declarations used across the GCC backend.
- There are no direct tests here; correctness is exercised indirectly through callers such as delay-slot scheduling.
- The existence of paired init/free entry points is a signal that the implementation keeps internal mutable state and cache allocations.
