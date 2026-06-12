# Research: sources/gcc/gcc/config/visium/visium.h

## Purpose
`visium.h` is the target configuration header for the Visium GCC port. It describes the target’s compiler-driver specs, preprocessor builtins, storage model, type sizes, register file, calling convention macros, stack/frame layout, assembler syntax, and many backend constants that generic GCC code and `visium.cc` consume.

## Important APIs/Data Structures
- Driver specs: `ASM_SPEC`, `CPP_SPEC`, `LIB_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`.
- Preprocessor hook macro: `TARGET_CPU_CPP_BUILTINS()`, which defines `__VISIUM__` and architecture-feature macros.
- Per-function initialization hook macro: `INIT_EXPANDERS visium_init_expanders ()`.
- Register definitions: `FIRST_PSEUDO_REGISTER`, `RETURN_REGNUM`, `LINK_REGNUM`, `STACK_POINTER_REGNUM`, `FRAME_POINTER_REGNUM`, `ARG_POINTER_REGNUM`, `FLAGS_REGNUM`, FP/MDB/MDC register ranges.
- Register allocation tables: `FIXED_REGISTERS`, `CALL_REALLY_USED_REGISTERS`, `REG_ALLOC_ORDER`, `REG_CLASS_NAMES`, `REG_CLASS_CONTENTS`.
- Calling-convention macros: `CUMULATIVE_ARGS`, `INIT_CUMULATIVE_ARGS`, `FUNCTION_ARG_REGNO_P`, `FUNCTION_VALUE_REGNO_P`, `MAX_ARGS_IN_GP_REGISTERS`, `MAX_ARGS_IN_FP_REGISTERS`.
- Stack and elimination macros: `STACK_GROWS_DOWNWARD`, `ELIMINABLE_REGS`, `INITIAL_ELIMINATION_OFFSET`.
- Assembler-output macros: `TEXT_SECTION_ASM_OP`, `DATA_SECTION_ASM_OP`, `ASM_OUTPUT_LABEL`, `ASM_OUTPUT_REG_PUSH`, `ASM_OUTPUT_REG_POP`, `REGISTER_NAMES`, and opcode formatting through `ASM_OUTPUT_OPCODE`.
- Externally implemented hooks referenced here: `visium_data_alignment`, `visium_hard_regno_rename_ok`, `visium_select_cc_mode`, `visium_epilogue_uses`, and other backend helpers supplied by `visium.cc`.

## Control Flow
- This header does not execute control flow by itself; instead it steers GCC through macro expansion and hook selection.
- During driver invocation, `ASM_SPEC`, `CPP_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, and `LIB_SPEC` control command-line translation to the assembler, linker, and runtime startup files.
- During preprocessing, `TARGET_CPU_CPP_BUILTINS()` emits target-defined macros depending on active features like `TARGET_MCM`, `TARGET_BMI`, and `TARGET_FPU_IEEE`.
- During RTL expansion and register allocation, GCC consults register-number, class, and stack-layout macros from this header to decide legal hard registers, elimination offsets, argument registers, and return registers.
- During final assembly output, formatting macros and naming tables define how labels, alignment, comments, immediates, and register names are printed.

## Dependencies
- Depends on symbols and option bits defined by the rest of the Visium port, such as `TARGET_MCM`, `TARGET_BMI`, `TARGET_FPU`, `visium_cpu`, `PROCESSOR_GR5`, and `PROCESSOR_GR6`.
- Delegates several semantics to implementation functions in `visium.cc`, including alignment, condition-code selection, epilogue usage, and rename legality.
- Consumed by GCC generic target code and by machine-description-generated code that expects these macros to exist.

## Integration Points
- Primary companion implementation file is `sources/gcc/gcc/config/visium/visium.cc`.
- Influences GCC driver behavior, preprocessing, register allocation, calling convention lowering, stack frame elimination, exception return handling, trampoline generation, and assembly emission.
- Supplies architectural constants that machine descriptions and generated backend code expect to be consistent with actual instruction semantics.

## Risks
- Many definitions are cross-coupled: a wrong register number, register-class mask, or argument-register range can miscompile code in ways that are hard to localize.
- The header bakes in strict alignment, big-endian layout, and 32-bit pointer assumptions; accidental divergence from implementation code would create ABI inconsistencies.
- Assembler output macros are fragile because they shape the textual assembly interface directly.
- Multiple `MULTILIB_DEFAULTS`/CPU defaults and feature macros must stay consistent with command-line option handling in the implementation file and build system.

## Test/Build Signals
- Build signal: successful compilation of the Visium backend requires these macros to satisfy GCC’s target interface contracts.
- ABI signal: tests should check calling convention, struct return, varargs, and register allocation on both GR5 and GR6 variants.
- Assembly signal: `-S` tests can confirm register names, alignment directives, startup file selection, and opcode formatting.
- Layout signal: endian, type-size, and pointer-related tests should validate generated predefined macros and binary ABI expectations.
