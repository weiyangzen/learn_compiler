# Research: sources/gcc/gcc/addresses.h

## Purpose
This header normalizes the target hooks/macros GCC uses to validate base and index registers in addressing modes. It gives common code a single inline interface despite historical macro variation across back ends.

## Important APIs/data structures
- Inline wrappers: `base_reg_class`, `index_reg_class`, `ok_for_base_p_1`, and `regno_ok_for_base_p`.
- Uses GCC target concepts such as `machine_mode`, `addr_space_t`, `enum reg_class`, `enum rtx_code`, and `rtx_insn`.
- `regno_ok_for_base_p` also consults global register allocation state via `reg_renumber` and `FIRST_PSEUDO_REGISTER`.

## Control flow
- Each wrapper chooses the most specific target-provided macro available, falling back through progressively older macro conventions.
- `regno_ok_for_base_p` first resolves pseudos to hard registers after allocation, then delegates to `ok_for_base_p_1`.

## Dependencies
- Assumes many GCC backend macros may or may not be defined by the current target.
- Requires surrounding GCC declarations for register classes, RTL codes, and register renumbering globals.

## Integration points
- Included by backend or common addressing code that wants a stable API instead of repeated macro ladders.
- Bridges old and new target port conventions, reducing conditional code elsewhere in GCC.

## Risks
- Semantics depend entirely on whichever target macro happens to be defined; subtle target-port inconsistencies can hide behind the wrapper.
- The wrapper can only normalize signatures, not reconcile semantic mismatches between old target hooks.

## Test/build signals
- Header-only; compile success across many targets is the main validation signal.
- Because it is backend-facing, regressions usually appear as miscompiled addressing decisions or target build breaks rather than explicit unit test failures.
