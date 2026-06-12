# Research: sources/gcc/gcc/config/pdp11/pdp11.h

## Purpose
This header defines the PDP-11 target ABI contract: type sizes, endianness, register classes, stack layout, addressing rules, assembler syntax macros, return-value conventions, and links to PDP-11 helper functions.

## Important APIs/Data Structures
- CPU/FPU register predicates such as `LOAD_FPU_REG_P`, `FPU_REG_P`, and `CPU_REG_P`.
- Data layout macros: `INT_TYPE_SIZE`, `UNITS_PER_WORD`, `POINTER_BOUNDARY`, `STRICT_ALIGNMENT`, `WORDS_BIG_ENDIAN`, `FLOAT_WORDS_BIG_ENDIAN`.
- Register infrastructure: `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `enum reg_class`, `REG_CLASS_CONTENTS`, `REGNO_REG_CLASS`.
- Call/frame macros: `BASE_RETURN_VALUE_REG`, `INIT_CUMULATIVE_ARGS`, `ELIMINABLE_REGS`, `INITIAL_ELIMINATION_OFFSET`, `PUSH_ROUNDING`.
- Assembler integration: section ops, label/ref/output macros, `REGISTER_NAMES`, `ASM_OUTPUT_*`, `PRINT_OPERAND_ADDRESS`, `TRAMPOLINE_SIZE`.

## Control Flow
- GCC’s generic passes query this file constantly through tm macros for data layout, register allocation, calling convention, and final asm syntax.
- Addressing checks branch on `REG_OK_STRICT`, letting reload use stricter register validation than earlier passes.
- Conditional-code behavior is delegated to `pdp11_cc_mode`, and compare elimination is enabled by overriding `TARGET_FLAGS_REGNUM` and `TARGET_FIXED_CONDITION_CODE_REGS`.

## Dependencies
- Depends on `pdp11.cc` implementations and `pdp11-modes.def` float-mode changes.
- Uses GCC core macros for target builtins, section output, register classes, and trampoline support.

## Integration Points
- Main static contract consumed by the machine description and backend implementation.
- Shapes front-end-visible ABI facts like `int` width, `wchar_t`, pointer mode, and signed-char default.
- Provides the assembler dialect abstraction layer that `pdp11.cc` fills in.

## Risks
- Type-size and endian definitions are ABI-critical.
- The target models a mixed integer/floating environment with several assembler dialects; inconsistencies between macros and implementation are risky.
- The header admits no argument registers, so call ABI assumptions elsewhere must stay aligned with stack-only argument passing.

## Test/Build Signals
- ABI tests around `int`, `wchar_t`, structure layout, and return values are high-signal.
- Addressing-mode tests, assembler syntax tests, and register-class/reload tests exercise the majority of this file.
