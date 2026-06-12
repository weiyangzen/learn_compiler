# Research: sources/gcc/gcc/regcprop.h

## Purpose
`regcprop.h` is the narrow public interface for the hard-register copy-propagation implementation in `regcprop.cc`. It exposes a single helper for running forward hard-register copy propagation on one basic block without involving debug-insn handling.

## Important APIs/Data Structures
- Declares `void copyprop_hardreg_forward_bb_without_debug_insn (basic_block bb);`
- The header itself defines no data structures; it assumes `basic_block` is already visible from surrounding GCC RTL headers.

## Control Flow
This header has no executable logic. Its control-flow role is architectural: it allows other passes to call a constrained subset of the full hard-register propagation machinery without instantiating the full function pass. The implementation comment in `regcprop.cc` says this entry point is currently used for shrink-wrapping, and it deliberately suppresses debug-insn processing.

## Dependencies
- Directly depends on the GCC CFG type `basic_block`.
- Indirectly couples includers to `regcprop.cc`, where the helper allocates temporary `value_data`, toggles `skip_debug_insn_p`, and invokes the block walker.
- Protected by include guard `GCC_REGCPROP_H`.

## Integration Points
- Serves as the only declared cross-file API for `regcprop.cc` in this subset.
- Lets other RTL passes reuse block-local hard-register propagation logic without depending on the pass manager entry point `make_pass_cprop_hardreg`.
- Because it omits extra includes, integration assumes callers already include the normal GCC backend headers that define `basic_block`.

## Risks
- The interface is intentionally minimal but also underspecified: callers need external knowledge that debug insns are skipped and that the helper only does local block propagation.
- Since the declaration exposes only a side-effecting routine, any change in `regcprop.cc` semantics can affect shrink-wrap or other callers without header-level cues.
- Missing required prior includes for `basic_block` would surface as compile failures in includers rather than being guarded here.

## Test/Build Signals
- The primary build signal is successful compilation of includers with `basic_block` in scope.
- Runtime validation depends on the implementation in `regcprop.cc`; this header contributes only linkage/interface correctness.
- Any signature drift between declaration and definition would be caught at compile/link time.

