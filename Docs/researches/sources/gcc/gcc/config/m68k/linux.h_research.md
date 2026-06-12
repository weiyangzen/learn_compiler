# Research: sources/gcc/gcc/config/m68k/linux.h

## Purpose
Defines Motorola 68k GNU/Linux ELF target behavior: assembler and linker specs, ABI defaults, jump-table form, profiler emission, return-value conventions, cache flushing, and libc initialization hooks.

## Important APIs/Data Structures
- Driver/assembler macros:
  - `ASM_SPEC`, `CPP_SPEC`, `LINK_SPEC`
  - `GLIBC_DYNAMIC_LINKER`, `MUSL_DYNAMIC_LINKER`
- ABI/layout macros:
  - `PREFERRED_STACK_BOUNDARY`
  - `STRICT_ALIGNMENT`, `M68K_HONOR_TARGET_STRICT_ALIGNMENT`
  - `REGISTER_PREFIX`, `LOCAL_LABEL_PREFIX`, `USER_LABEL_PREFIX`, `ASM_COMMENT_START`
- Control-transfer and tablejump macros:
  - `ASM_RETURN_CASE_JUMP`
  - `JUMP_TABLES_IN_TEXT_SECTION`
- Data/section emission:
  - `ASM_OUTPUT_ALIGN`
  - `BSS_SECTION_ASM_OP`
  - `ASM_OUTPUT_ALIGNED_BSS`
- Call ABI and profiler hooks:
  - `FUNCTION_PROFILER`
  - `FUNCTION_VALUE_REGNO_P`
  - `FUNCTION_VALUE`
  - `LIBCALL_VALUE`
  - `NEEDS_UNTYPED_CALL`
  - `DEFAULT_PCC_STRUCT_RETURN`
- Trampoline/cache helpers:
  - `FINALIZE_TRAMPOLINE`
  - `CLEAR_INSN_CACHE`
- Backend hook binding:
  - `TARGET_ASM_FILE_END`
  - `TARGET_INIT_LIBFUNCS`

## Control Flow
No conventional functions are defined here; behavior is macro-driven:
- command-line assembly and link options are expanded by driver specs;
- `ASM_RETURN_CASE_JUMP` selects jump-table addressing forms based on `TARGET_COLDFIRE`, register class, and long-offset settings;
- `FUNCTION_PROFILER` emits either PIC or non-PIC `mcount` call sequences;
- `CLEAR_INSN_CACHE` performs an inline Linux syscall sequence using fixed registers.

## Dependencies
- Depends on generic GNU/Linux support macros like `GNU_USER_TARGET_OS_CPP_BUILTINS()` and `GNU_USER_DYNAMIC_LINKER`.
- Calls backend functions `m68k_function_value`, `m68k_libcall_value`, and `m68k_init_sync_libfuncs`.
- Uses target flags such as `TARGET_COLDFIRE`, `TARGET_LONG_JUMP_TABLE_OFFSETS`, `TARGET_68881`, and `flag_pic`.

## Integration Points
- Included by M68K Linux target configurations.
- Works with m68k backend code for ABI return-value handling and sync libfunc setup.
- Affects assembler syntax, dynamic linker selection, profiling, switch lowering, and trampoline cache coherency.

## Risks
- Inline syscall cache-flush logic is Linux-specific and assumes register assignments and syscall numbering remain correct.
- The jump-table macro contains several target-mode branches; incorrect target flags can miscompile switch statements.
- ABI return-register logic depends on FPU availability and interacts with untyped-call support.

## Test/Build Signals
- Signals include successful Linux-target builds, correct driver `-dynamic-linker` expansion, expected `mcount` sequences under PIC and non-PIC, and switch-statement assembly tests across classic M68K and ColdFire variants.
