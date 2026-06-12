# Research: sources/gcc/gcc/config/rx/rx.h

## Purpose
`rx.h` is the RX target configuration header for GCC. It defines the RX ABI contract, driver specs, preprocessor builtins, register classes, assembler and linker conventions, section names, alignment rules, and numerous target macros that GCC uses while building and compiling for Renesas RX.

## Important APIs/Data Structures
- Driver/spec macros:
  - `TARGET_CPU_CPP_BUILTINS()`
  - `CC1_SPEC`, `CPP_SPEC`, `ASM_SPEC`, `LIB_SPEC`, `LINK_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`
- Data model and ABI constants:
  - `UNITS_PER_WORD`, `POINTER_SIZE`, `SIZE_TYPE`, `PTRDIFF_TYPE`, `WCHAR_TYPE`
  - `FUNCTION_BOUNDARY`, `STACK_BOUNDARY`, `PARM_BOUNDARY`, `MOVE_MAX`, `STRICT_ALIGNMENT`
- Register model:
  - `enum reg_class { NO_REGS, GR_REGS, ALL_REGS, LIM_REG_CLASSES }`
  - `REG_CLASS_NAMES`, `REG_CLASS_CONTENTS`, `FIRST_PSEUDO_REGISTER`
  - fixed register numbers such as `STACK_POINTER_REGNUM`, `FUNC_RETURN_REGNUM`, `FRAME_POINTER_REGNUM`, `STATIC_CHAIN_REGNUM`, `CC_REGNUM`, `GP_BASE_REGNUM`
  - `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `REG_ALLOC_ORDER`
- Addressing and argument macros:
  - `RTX_OK_FOR_BASE`, `REGNO_OK_FOR_BASE_P`, `RETURN_ADDR_RTX`, `INCOMING_RETURN_ADDR_RTX`
  - `CUMULATIVE_ARGS`, `INIT_CUMULATIVE_ARGS`
- Section/assembly formatting:
  - `DATA_SECTION_ASM_OP`, `SDATA_SECTION_ASM_OP`, `READONLY_DATA_SECTION_ASM_OP`, `BSS_SECTION_ASM_OP`, `SBSS_SECTION_ASM_OP`
  - `TEXT_SECTION_ASM_OP`, `CTORS_SECTION_ASM_OP`, `DTORS_SECTION_ASM_OP`
  - `ASM_OUTPUT_*` formatting helpers for alignment, strings, symbols, case vectors, common objects, sizes, and types.
- Debug/behavioral macros:
  - `PREFERRED_DEBUGGING_TYPE`, `DWARF2_DEBUGGING_INFO`
  - `ALLOW_RX_FPU_INSNS`, `SELECT_CC_MODE`, `ADJUST_INSN_LENGTH`

## Control Flow
- GCC reads this header at target-build time to configure the RX port before backend logic in `rx.cc` runs.
- Front-end preprocessing uses `TARGET_CPU_CPP_BUILTINS()` and `CPP_SPEC` to emit macros based on CPU type, endianness, ABI mode, PID mode, small-data mode, and string-instruction support.
- The driver uses spec strings to translate command-line options into compiler, assembler, library, and linker invocations.
- Register allocation and addressing validation rely on the register-class and `RTX_OK_FOR_BASE` macros during reload/allocation.
- Assembly emission flows through the section and `ASM_OUTPUT_*` macros, with major branching on `TARGET_AS100_SYNTAX` to support both Renesas assembler syntax and GAS syntax.
- Several macros delegate dynamic decisions back into `rx.cc`, for example `SELECT_CC_MODE` and `ADJUST_INSN_LENGTH`.

## Dependencies
- Depends on many target variables and functions not defined here but consumed by the macros, such as `rx_cpu_type`, `TARGET_BIG_ENDIAN_DATA`, `TARGET_AS100_SYNTAX`, `rx_small_data_limit`, `rx_align_for_label`, `rx_select_cc_mode`, and `rx_adjust_insn_length`.
- Uses GCC generic macros and types like `gen_rtx_REG`, `Pmode`, `HOST_WIDE_INT_PRINT_UNSIGNED`, `align_flags`, `DWARF2_DEBUG`, and section-selection helpers.
- Couples directly to backend implementations in `rx.cc` through macros like `INITIAL_ELIMINATION_OFFSET`, `SELECT_CC_MODE`, and `ADJUST_INSN_LENGTH`.

## Integration Points
- Defines the compile-driver contract for RX multilib and runtime startup objects.
- Establishes the ABI-visible register assignments consumed by prologue/epilogue generation and call lowering in `rx.cc`.
- Drives assembler text emitted by both GCC-generated code and runtime support code such as `crtstuff`.
- Exposes target feature macros to C/C++ user code, for example `__RX__`, `__RX_BIG_ENDIAN__`, `__RX_FPU_INSNS__`, `__RX_GCC_ABI__`, and the syntax-selection macros.

## Risks
- The header mixes architectural facts with policy decisions; changing a macro can alter frontend defines, ABI behavior, assembler output, and linker invocation simultaneously.
- `TARGET_AS100_SYNTAX` forks many emission paths, increasing the chance of one syntax path drifting from the other.
- The comments around small-data and PID base registers show tight register-pressure constraints; any macro-level register assignment change must stay consistent with `rx.cc`.
- Argument/return and section macros are ABI-significant. Silent changes here could break compatibility with existing RX binaries or toolchains.

## Test/Build Signals
- Build success depends on macro consistency with GCC core APIs and backend hook signatures.
- The presence of extensive spec macros and assembler formatting logic suggests coverage should include:
  - preprocessing macros per `-mcpu`, endianness, FPU, ABI, and syntax mode,
  - assembler output in both AS100 and GAS modes,
  - startup/link spec resolution for simulator vs non-simulator builds,
  - register allocation/addressing tests for RX base/index rules.
- DWARF and CFI-related macros indicate debug-format expectations should also be exercised by target tests.

