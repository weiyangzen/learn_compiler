# Research: sources/gcc/gcc/cfgcleanup.h

## Purpose
`cfgcleanup.h` defines the public entry points for RTL CFG cleanup and a few reusable matching utilities. It exposes the main cleanup driver plus helpers for cross-jump analysis, head-sequence matching, unreachable-block deletion, dead jump-table removal, and recognition of trivial return blocks.

## Important APIs/Data Structures
- `enum replace_direction { dir_none, dir_forward, dir_backward, dir_both }`: describes whether one instruction stream can replace another, or whether only exact mutual replacement is valid.
- `flow_find_cross_jump(...)`: finds matching tails between two basic blocks and reports the candidate starting instructions plus replacement direction.
- `flow_find_head_matching_sequence(...)`: finds matching instruction prefixes at block heads.
- `delete_unreachable_blocks()`: removes dead CFG regions.
- `delete_dead_jumptables()`: removes jump-table artifacts no longer referenced by live control flow.
- `cleanup_cfg(int mode)`: primary control-flow optimization/cleanup entry point.
- `bb_is_just_return(...)`: recognizes blocks that are effectively only a return sequence.

## Control Flow
The header suggests a cleanup pipeline with three layers:
- local structural recognition and instruction matching (`flow_find_cross_jump`, `flow_find_head_matching_sequence`, `bb_is_just_return`);
- destructive dead-structure cleanup (`delete_unreachable_blocks`, `delete_dead_jumptables`);
- whole-function fixed-point CFG cleanup (`cleanup_cfg`) that can combine forwarding, threading, cross-jumping, simplification, and merging depending on mode flags.

## Dependencies
- GCC RTL and CFG types (`basic_block`, `rtx_insn`).
- Cleanup modes are not declared here, but `cleanup_cfg(int mode)` clearly depends on mode flags defined elsewhere in CFG/RTL infrastructure.
- Cross-jump matching depends on instruction equivalence semantics implemented in `cfgcleanup.cc`.

## Integration Points
- RTL optimization passes call `cleanup_cfg` after transformations that create forwarder blocks, stale branches, duplicated tails, or dead regions.
- Other passes can reuse the matching helpers to ask whether two blocks have a mergeable prefix or suffix without re-implementing RTL equivalence logic.
- `delete_unreachable_blocks` and `delete_dead_jumptables` provide narrower maintenance hooks for passes that need cleanup but not the full optimizer loop.

## Risks
- The matching utilities encode subtle semantics around one-way replacement versus exact equivalence. Misinterpreting `replace_direction` could produce unsafe commoning.
- `cleanup_cfg` is intentionally graph-mutating and likely invalidates block ordering, edge identities, and profile distributions for callers that cache them.
- The API surface does not expose preconditions directly; callers need a valid RTL CFG and, for some optimizations, reasonably current dataflow/liveness information.

## Test/Build Signals
- The dedicated public helpers for matching and dead-structure cleanup suggest they are reused broadly enough to warrant stable declarations.
- The presence of a single top-level `cleanup_cfg` entry point implies GCC regression tests likely observe behavior through pass pipelines rather than by unit-testing individual helpers.
