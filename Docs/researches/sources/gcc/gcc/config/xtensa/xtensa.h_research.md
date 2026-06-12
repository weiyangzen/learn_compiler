# Research: sources/gcc/gcc/config/xtensa/xtensa.h

## Purpose

This header is the primary target-description contract for GCC's Xtensa backend. It translates Xtensa hardware configuration data from `xtensa-dynconfig.h` into GCC target macros, register file definitions, ABI rules, calling convention details, stack layout, assembler output hooks, profiling stubs, and unwind metadata. In practice, it tells generic GCC subsystems how to lower RTL, allocate registers, pass arguments, emit assembly, and reason about frames for Xtensa CPUs.

## Important APIs and Data Structures

- Feature-selection macros map dynamic configuration values into GCC-visible target capabilities, such as `TARGET_BIG_ENDIAN`, `TARGET_DENSITY`, `TARGET_HARD_FLOAT`, `TARGET_WINDOWED_ABI`, `TARGET_L32R`, and `TARGET_ABSOLUTE_LITERALS`. These drive conditional expansion in machine descriptions and backend hooks.
- `TARGET_CPU_CPP_BUILTINS()` injects preprocessor assertions and builtins such as `__xtensa__`, ABI markers, endianness markers, and configuration-dependent defines returned by `xtensa_get_config_strings()`.
- Storage-layout macros define the machine model seen by frontends and optimizers: endianness (`BITS_BIG_ENDIAN`, `BYTES_BIG_ENDIAN`, `WORDS_BIG_ENDIAN`), scalar widths, alignment rules, `UNITS_PER_WORD`, `STACK_BOUNDARY`, `PROMOTE_MODE`, and `DATA_ALIGNMENT`.
- Register numbering is fixed by `FIRST_PSEUDO_REGISTER` and the grouped ranges `GP_REG_FIRST..LAST`, `BR_REG_FIRST..LAST`, `FP_REG_FIRST..LAST`, and `ACC_REG_FIRST..LAST`, with classifier helpers such as `GP_REG_P` and `FP_REG_P`.
- `enum reg_class`, `REG_CLASS_NAMES`, `REG_CLASS_CONTENTS`, `REGNO_REG_CLASS`, `REG_ALLOC_ORDER`, and `ADJUST_REG_ALLOC_ORDER` define the register allocator's view of Xtensa integer, boolean, FP, stack-pointer, sibling-call, reload, and accumulator classes.
- `CUMULATIVE_ARGS` (`struct xtensa_args`) stores per-call argument state with `arg_words` and `incoming`, and is initialized by `INIT_CUMULATIVE_ARGS` / `INIT_CUMULATIVE_INCOMING_ARGS` through `init_cumulative_args`.
- Calling convention macros identify argument and return registers, including `GP_ARG_FIRST/LAST`, `GP_RETURN_FIRST/LAST`, `FUNCTION_ARG_REGNO_P`, `MAX_ARGS_IN_REGISTERS`, and the windowed-register mapping helpers `INCOMING_REGNO` and `OUTGOING_REGNO`.
- Frame and unwind hooks include `ELIMINABLE_REGS`, `INITIAL_ELIMINATION_OFFSET`, `SETUP_FRAME_ADDRESSES`, `DYNAMIC_CHAIN_ADDRESS`, `RETURN_ADDR_RTX`, `DWARF_FRAME_*`, `EH_RETURN_DATA_REGNO`, and `EH_RETURN_STACKADJ_RTX`.
- Assembly output hooks include `PRINT_OPERAND`, `PRINT_OPERAND_ADDRESS`, `ASM_OUTPUT_ALIGNED_BSS`, `ASM_OUTPUT_ADDR_VEC_ELT`, `ASM_OUTPUT_ADDR_DIFF_ELT`, `ASM_OUTPUT_ALIGN`, `ASM_OUTPUT_POOL_PROLOGUE`, `ASM_OUTPUT_SPECIAL_POOL_ENTRY`, `ASM_OUTPUT_DWARF_PCREL`, and `CRT_CALL_STATIC_FUNCTION`.

## Control Flow

The file is declarative rather than algorithmic, but it still imposes a clear flow across GCC phases:

1. Preprocessing and target setup begin with `xtensa-dynconfig.h`, whose `XCHAL_*` and `XSHAL_*` values are converted into `TARGET_*` macros. `TARGET_CPU_CPP_BUILTINS()` then exports these choices to the frontend preprocessor.
2. Type lowering and layout use the size, alignment, endianness, and promotion macros to determine how C/C++ objects map onto Xtensa words and memory.
3. Register allocation consults fixed-register masks, call-used masks, class tables, and allocation order. ABI-specific register behavior is split between the default windowed order and `xtensa_adjust_reg_alloc_order()` for call0 mode.
4. Call lowering uses `CUMULATIVE_ARGS`, argument-register ranges, and `FUNCTION_ARG_REGNO_P` to assign arguments and returns. Windowed ABI support remaps visible incoming and outgoing registers through `INCOMING_REGNO` and `OUTGOING_REGNO`.
5. Frame elimination and prologue/epilogue generation rely on `ELIMINABLE_REGS`, `INITIAL_ELIMINATION_OFFSET`, `HARD_FRAME_POINTER_REGNUM`, `EPILOGUE_USES`, and stack-boundary macros to select stack-pointer or hard-frame-pointer based addressing.
6. RTL address validation and PIC legality checks use `REGNO_OK_FOR_BASE_P`, `BASE_REG_P`, `CONSTANT_ADDRESS_P`, and `LEGITIMATE_PIC_OPERAND_P`.
7. Final assembly emission uses the print/output macros for labels, jump tables, literal pools, BSS, EH relocations, profiling calls, and static constructor/destructor trampolines.
8. Debugging and unwinding consume the DWARF frame column and return-address macros, with special handling for Xtensa register windows and frame walking limitations.

## Dependencies

- Direct include dependency: `xtensa-dynconfig.h`, which supplies hardware/ABI capability macros such as `XCHAL_HAVE_*`, `XSHAL_*`, and `XTENSA_MARCH_EARLIEST`.
- Backend implementation dependency: many macros dispatch into functions implemented in `xtensa.cc`, including `xtensa_get_config_strings`, `xtensa_debugger_regno`, `xtensa_adjust_reg_alloc_order`, `xtensa_regno_to_class`, `xtensa_initial_elimination_offset`, `xtensa_setup_frame_addresses`, `xtensa_return_addr`, `print_operand`, `print_operand_address`, and `xtensa_output_literal`.
- GCC core dependency: the header assumes standard GCC target infrastructure types/macros such as `machine_mode`, `GET_MODE_CLASS`, `QImode`, `SImode`, `tree` codes, RTL constructors like `gen_rtx_PLUS`, symbol predicates, DWARF encoding constants, `flag_pic`, `flag_stack_protect`, `flag_sanitize`, and section-switching helpers.
- Toolchain dependency: assembler and linker behavior matters for literal placement, `@PLT`, `@pcrel`, jump tables, `callx*`, `movi`, and ABI-specific `CRT_CALL_STATIC_FUNCTION` expansions.

## Integration Points

- Machine description files consume many of the `TARGET_*` feature macros to enable or disable Xtensa-specific instruction patterns.
- GCC frontend preprocessing integrates through `TARGET_CPU_CPP_BUILTINS()` and the `CPP_SPEC` / `EXTRA_SPECS` path.
- IRA/reload integrate through register-class tables, call-used masks, fixed-register masks, and the explicit allocation order.
- Call expansion integrates through `CUMULATIVE_ARGS`, register-number conventions, and ABI-specific hard-frame-pointer selection.
- Prologue/epilogue, frame-pointer elimination, builtins like `__builtin_return_address`, and unwinding all depend on the frame macros and Xtensa-specific helper hooks.
- Final assembly and object emission integrate through the `ASM_OUTPUT_*`, section, comment, and register-name macros.
- Runtime support integrates via `_mcount` profiling calls and the ABI-specific `CRT_CALL_STATIC_FUNCTION` sequences used by crt startup/shutdown code.

## Risks

- The header hardcodes many ABI-sensitive constants. If `xtensa-dynconfig.h`, assembler support, or `xtensa.cc` helper logic drift out of sync, GCC can silently mis-handle argument registers, return registers, or unwind metadata.
- Windowed ABI support is especially fragile because register numbers are remapped dynamically while unwind and frame-walk behavior is only partially representable in DWARF. The comments explicitly note limitations for `__builtin_return_address` and `__builtin_frame_address` when `count > 0` or `alloca` is involved.
- `STRICT_ALIGNMENT`, promotion, and byte-access rules encode nontrivial assumptions about hardware load/store behavior. A mismatch could produce wrong-code or latent performance regressions.
- Literal-pool and PIC handling depend on assembler relaxation and section placement details. Errors there can surface only at assembly/link time rather than in GCC proper.
- `CALL_REALLY_USED_REGISTERS` is intentionally post-processed by target hooks, so misunderstanding the bit encoding or ABI mode can corrupt caller/callee-save behavior.

## Test/Build Signals

- Successful preprocessing should emit Xtensa builtins consistent with the selected ABI and endianness, especially `__XTENSA_WINDOWED_ABI__` vs `__XTENSA_CALL0_ABI__`, `__XTENSA_EB__` vs `__XTENSA_EL__`, and any strings returned by `xtensa_get_config_strings()`.
- Backend build correctness depends on `xtensa.cc` providing every helper referenced by macro, and on GCC core headers defining the expected RTL, DWARF, and section interfaces.
- Good compiler test coverage would include ABI-specific argument passing, register allocation behavior, frame-pointer elimination, unwind/debug info generation, PIC calls to `_mcount`, jump-table emission, literal-pool output, and builtins involving frame/return address inspection.
- Link/assembly failures around `callx*`, `@PLT`, `@pcrel`, literal placement, or crt static-function calls are strong signals that this header's assembler-output contract no longer matches the Xtensa binutils/runtime environment.
