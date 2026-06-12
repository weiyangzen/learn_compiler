# Research: sources/gcc/gcc/config/pa/pa32-regs.h

## Purpose
This file defines the 32-bit PA-RISC hard-register model for GCC, including fixed/call-used sets, allocation order, mode compatibility, debugger numbering, register classes, and assembler-visible register names.

## Important APIs/Data Structures
- `FIRST_PSEUDO_REGISTER = 90`.
- Register bitmaps: `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `REG_ALLOC_ORDER`.
- Register-mode helpers: `PA_HARD_REGNO_NREGS`, `VALID_FP_MODE_P`, `PA_HARD_REGNO_MODE_OK`.
- Debug/unwind mappings: `DEBUGGER_REGNO`, `DWARF_FRAME_REGNUM`.
- `enum reg_class` with `NO_REGS`, `R1_REGS`, `GENERAL_REGS`, `FPUPPER_REGS`, `FP_REGS`, `GENERAL_OR_FP_REGS`, `SHIFT_REGS`, `ALL_REGS`.
- Naming tables: `REGISTER_NAMES`, `ADDITIONAL_REGISTER_NAMES`.

## Control Flow
- GCC register allocation consults `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, and `REG_ALLOC_ORDER` to decide availability and spill pressure.
- Reload and constraint resolution use `REGNO_REG_CLASS`, `CLASS_MAX_NREGS`, and `PA_HARD_REGNO_MODE_OK`.
- Mode legality branches on PA 1.0 vs 1.1 behavior, especially for floating-point halves and DImode support.
- Debug info generation maps compiler register numbers through the debugger/DWARF macros.

## Dependencies
- Requires architectural predicates from `pa.h`, especially `TARGET_PA_11`, `TARGET_SOFT_FLOAT`, `UNITS_PER_WORD`, and `FP_REGNO_P`.
- Consumed by PA machine descriptions and reload logic throughout the backend.

## Integration Points
- Central contract between `pa.h` generic logic and actual PA32 register allocation.
- Affects calling convention through `FUNCTION_ARG_REGNO_P`.
- Feeds assembler output, debugger numbering, and floating-point mode legality.

## Risks
- The PA 1.0/1.1 split is subtle; incorrect mode legality can create invalid RTL or impossible reloads.
- FP half-register modeling is nontrivial and comments note performance workarounds tied to allocation order.
- Any change here is ABI- and debugger-visible.

## Test/Build Signals
- Reload/regalloc tests for PA32 are primary validation.
- Debugger and DWARF register mapping tests are relevant for unwinding correctness.
- Assembly tests involving FP argument registers, DImode values, and register constraints would exercise this file.
