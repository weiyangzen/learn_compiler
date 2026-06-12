# Research: sources/gcc/gcc/config/epiphany/resolve-sw-modes.cc

## Purpose
Implements a cleanup RTL pass that resolves Epiphany `FP_MODE_ROUND_UNKNOWN` mode-setting instructions after mode-switch optimization, inserting edge fixups where necessary.

## Important APIs/Data Structures
- `pass_resolve_sw_modes` / `make_pass_resolve_sw_modes`.
- Uses `MACHINE_FUNCTION(cfun)->unknown_mode_sets` to decide whether full resolution work is needed.
- Scans `CODE_FOR_set_fp_mode` instructions and consults DF liveness (`DF_LIVE_IN`) and `REG_UNUSED` notes.
- Uses a `vec<basic_block>` worklist and `sbitmap` visited set.

## Control Flow
1. If no unknown mode sets remain, the pass finalizes each mode-setting insn by copying its source into later operands.
2. Otherwise it initializes DF, scans all basic blocks, and chooses a concrete rounding mode for each unknown setter when possible.
3. Ambiguous blocks are queued for successor-edge repair.
4. The worklist propagates through CFG edges; if a successor needs the opposite rounding mode, the pass synthesizes a new `emit_set_fp_mode` sequence on that edge.
5. Inserted edge sequences are committed at the end.

## Dependencies
- Requires Epiphany-specific conventions for `set_fp_mode` pattern operands and register numbers such as `FP_NEAREST_REGNUM` and `FP_TRUNCATE_REGNUM`.
- Uses GCC CFG/RTL/DF APIs including `insert_insn_on_edge` and `commit_edge_insertions`.

## Integration Points
- Registered from `epiphany_init` after standard mode-switching clones.
- Depends on the earlier insertion/use-tracking work done by `mode-switch-use.cc` and `epiphany_mode_needed`.
- Mutates RTL in a way that later passes can treat as ordinary concrete mode-setting code.

## Risks
- Subtle dataflow mistakes can leave inconsistent FP rounding state across CFG edges.
- The pass encodes target-specific knowledge of pattern shapes and liveness notes; changes to `set_fp_mode` generation must stay synchronized.

## Test/Build Signals
- Build signal is successful compilation against GCC RTL/CFG APIs.
- Useful validation includes RTL dumps for functions mixing nearest/truncate FP operations across branches and exception edges, ensuring edge insertions appear only when needed.
