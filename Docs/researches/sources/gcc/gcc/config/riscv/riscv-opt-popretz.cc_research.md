# Research: sources/gcc/gcc/config/riscv/riscv-opt-popretz.cc

## Purpose
This file implements a late RTL optimization pass that replaces `li a0, 0` plus `cm.popret` with the more compact `cm.popretz` form for the Zcmp extension. The pass exists because earlier generation interfered with shrink-wrapping and a peephole2 approach is too fragile for the relevant instruction spacing.

## Important APIs/Data Structures
- `pass_data_combine_popretz`: pass metadata.
- `class pass_combine_popretz : public rtl_opt_pass`
  - `gate(function *)`: requires `TARGET_ZCMP` and no frame pointer.
  - `execute(function *)`: performs the scan and rewrite.
- `riscv_popret_insn_p(int)`: recognizes all `gpr_multi_popret_*` instruction codes.
- `riscv_code_for_popretz(int)`: maps each popret instruction code to the corresponding popretz code.

## Control Flow
The pass only scans predecessors of the function exit block, because that is where `cm.popret` can appear. For each candidate jump instruction, it recognizes a popret pattern, scans backward to find a `(use a0)` pseudo-instruction, and then the nearest prior definition of `a0`. If that definition is `a0 := 0` and there are no intervening references to `a0`, the pass extracts the stack-adjustment immediate from the original `PARALLEL` popret pattern, generates the matching `cm.popretz`, inserts it, and removes the original popret, use, and zero-definition instructions.

## Dependencies
The file depends on RTL instruction codes from `insn-config.h` and generator entry points from `insn-opinit.h`, along with generic RTL manipulation helpers such as `recog_memoized`, `emit_insn_after`, and `remove_insn`.

## Integration Points
- Exposed through `make_pass_combine_popretz`.
- Registered in `riscv-passes.def` before branch shortening.
- Special-cases Zcmp epilogue instruction families generated elsewhere in the backend.

## Risks
This pass assumes a very specific RTL shape for popret instructions and for the use/def pattern around `a0`. If surrounding RTL generation changes, the pass may silently stop firing or fire incorrectly. The scan also stops at the first prior `a0` definition, so noncanonical epilogue shaping could block profitable transforms.

## Test/Build Signals
There are no local selftests. Expected signals are code-generation differences in Zcmp epilogues and pass-order sensitivity around shrink-wrapping and branch-shortening stages. Build failures would most likely come from stale instruction-code names if the machine description changes.
