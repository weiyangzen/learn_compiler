# Research: sources/gcc/gcc/config/epiphany/mode-switch-use.cc

## Purpose
Implements a custom RTL pass that inserts synthetic `USE`/`CLOBBER` markers for instructions participating in Epiphany mode switching, especially FPU control-mode tracking.

## Important APIs/Data Structures
- `insert_uses()` walks instructions and queries `epiphany_mode_needed`.
- `TARGET_INSERT_MODE_SWITCH_USE` is called when a mode-sensitive insn is found.
- `df_insn_rescan` updates dataflow after pattern modification.
- `pass_mode_switch_use` and `make_pass_mode_switch_use` expose the pass to `epiphany.cc`.

## Control Flow
1. The pass iterates mode-switch entities in reverse order based on `NUM_MODES_FOR_MODE_SWITCHING`.
2. For each RTL instruction, it skips non-insns and entities with disabled optimization.
3. It asks `epiphany_mode_needed` whether the insn requires a mode.
4. If so, it invokes the target insertion hook and rescans the modified insn in DF.

## Dependencies
- Depends on Epiphany target hooks/macros from `tm_p.h`, especially `OPTIMIZE_MODE_SWITCHING`, `NUM_MODES_FOR_MODE_SWITCHING`, and `TARGET_INSERT_MODE_SWITCH_USE`.
- Uses generic GCC RTL pass infrastructure and DF analysis.

## Integration Points
- Registered from `epiphany_init` in `epiphany.cc`.
- Pairs with `epiphany_insert_mode_switch_use` and the later cleanup pass in `resolve-sw-modes.cc`.
- Makes hidden control-register dependencies visible to subsequent mode-switch analysis.

## Risks
- The pass assumes the target hook mutates patterns consistently and that DF rescans are sufficient.
- Ordering relative to the standard mode-switch pass is important; the comment explicitly notes it should probably be merged upstream, which implies maintenance risk.

## Test/Build Signals
- Build signal is successful pass registration and compilation against GCC pass APIs.
- Effective testing is RTL dump comparison showing inserted `USE`/`CLOBBER` nodes around FP-mode-sensitive instructions.
