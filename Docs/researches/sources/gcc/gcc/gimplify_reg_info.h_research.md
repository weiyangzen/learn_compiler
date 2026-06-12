# Research: sources/gcc/gcc/gimplify_reg_info.h

## Purpose
This header defines `gimplify_reg_info`, a helper used while gimplifying extended `asm` operands. Its role is to track register usage across alternatives, outputs, inputs, early-clobber constraints, and explicit clobber lists so the gimplifier can detect illegal overlaps.

## Important APIs/Data Structures
- Class `gimplify_reg_info`.
- Internal storage: dynamically allocated `HARD_REG_SET` buffers for per-alternative outputs, inputs, and early-clobber data, plus aggregate sets for register-asm inputs, outputs, and clobbers.
- Public mutable field `tree operand`: the current operand whose type supplies the register mode.
- Mutation/query methods: `set_output`, `set_input`, `set_reg_asm_output`, `set_reg_asm_input`, `set_early_clobbered`, `set_clobbered`, plus corresponding `test_*` and `is_*` queries.

## Control Flow
Construction sizes the backing buffer from the number of alternatives and outputs, zeroes all register sets, and short-circuits for basic asm with no alternatives. Callers then set `operand`, record constraints as they walk asm operands, and query for overlaps. The private `test` helper expands a starting hard register over the current operand mode via `end_hard_regno` so multi-register operands are checked correctly. Destruction releases the allocated buffer.

## Dependencies
It includes `regs.h` and depends on GCC register-set primitives such as `HARD_REG_SET`, `CLEAR_HARD_REG_SET`, `TEST_HARD_REG_BIT`, `SET_HARD_REG_BIT`, `add_to_hard_reg_set`, `overlaps_hard_reg_set_p`, and `end_hard_regno`. It also assumes `TREE_TYPE`, `TYPE_MODE`, and `machine_mode` are available from the surrounding compile context.

## Integration Points
The class is not standalone; it is a utility for gimplification code that parses inline asm constraints. Its queries are designed to drive diagnostics for conflicts between outputs, inputs, early-clobbers, and explicit clobbers.

## Risks
`operand` must be set before any mode-sensitive method is called. If not, `TYPE_MODE (TREE_TYPE (operand))` will be invalid. The object also assumes callers pass consistent alternative and output indexes; violations trip `gcc_checking_assert` in checking builds but could hide logic errors otherwise.

## Test/Build Signals
Checking builds provide good signals through `gcc_checking_assert`. Build failures would also surface quickly if register-set APIs or `tree` typing changed. There are no runtime self-tests here; correctness relies on asm constraint handling paths exercising the overlap queries.
