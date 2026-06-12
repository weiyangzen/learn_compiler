# Research: sources/gcc/gcc/config/stormy16/stormy16.h

## Purpose
This header is the architectural contract for the Xstormy16 GCC port. It describes the target’s driver specs, data layout, register file, stack model, calling convention, assembler syntax, debug defaults, and numerous target macros that generic GCC code and `stormy16.cc` rely on.

## Important APIs/Data Structures
- Driver and runtime configuration is defined by `ASM_SPEC`, `LINK_SPEC`, `LIB_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, and `TARGET_CPU_CPP_BUILTINS()`.
- Storage and type layout are captured by `BITS_BIG_ENDIAN`, `BYTES_BIG_ENDIAN`, `WORDS_BIG_ENDIAN`, `UNITS_PER_WORD`, `PROMOTE_MODE`, integer-size macros, `SIZE_TYPE`, `PTRDIFF_TYPE`, and `WCHAR_TYPE` settings.
- Register topology is specified by `FIRST_PSEUDO_REGISTER`, `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `REG_ALLOC_ORDER`, `enum reg_class`, `REG_CLASS_CONTENTS`, and `REGNO_REG_CLASS`.
- Stack and frame behavior are encoded in `STACK_PUSH_CODE`, `FRAME_GROWS_DOWNWARD`, `ARGS_GROW_DOWNWARD`, `RETURN_ADDR_RTX`, `INCOMING_RETURN_ADDR_RTX`, `INCOMING_FRAME_SP_OFFSET`, and the dedicated stack/frame registers.
- ABI macros include `ELIMINABLE_REGS`, `INITIAL_ELIMINATION_OFFSET`, `CUMULATIVE_ARGS`, `FUNCTION_ARG_REGNO_P`, `RETURN_VALUE_REGNUM`, and `EPILOGUE_USES`.
- Assembler interface macros include section directives, symbol-output forms, register names, push/pop output, dispatch-table output, comment syntax, alignment directives, and debug-format choices.

## Control Flow
The file contains almost no executable logic, but it defines the control decisions later code follows. Compile-time macros establish a 16-bit-word, mixed-endianness model, then choose how arguments move through registers versus stack, how frames are eliminated, and how the assembler should spell every major directive.

`CUMULATIVE_ARGS` is notably simple: it is just an `int` word count. That choice drives later function-argument logic in `stormy16.cc`. Likewise, `SECONDARY_RELOAD_CLASS`, `INITIAL_ELIMINATION_OFFSET`, `PUSH_ROUNDING`, `FUNCTION_PROFILER`, and `TARGET_ASM_INIT_SECTIONS` delegate specific decisions into implementation code while preserving a macro-level ABI contract here.

## Dependencies
- Depends on GCC core macros, machine modes, and RTL constructors.
- Calls out to backend implementation functions such as `xstormy16_secondary_reload_class`, `xstormy16_initial_elimination_offset`, `xstormy16_push_rounding`, `xstormy16_epilogue_uses`, `xstormy16_function_profiler`, `xstormy16_asm_output_aligned_common`, `xstormy16_output_addr_vec`, and `xstormy16_asm_init_sections`.
- Assumes DWARF2 debug support and a GNU-style assembler/linker environment for sections like `.ctors` and `.dtors`.

## Integration Points
- `stormy16.cc` is the main implementation companion; many macros here are thin wrappers around its exported functions.
- Frontends see this file through predefined macros, type sizes, `wchar_t` layout, and calling convention rules.
- Assembler integration is unusually explicit: label references for functions are wrapped as `@fptr(name)`, and special local/common output is delegated for attribute-sensitive cases.
- Debug integration is set to prefer DWARF2, with `DWARF2_ADDR_SIZE` explicitly widened to 4 bytes even though the architectural pointer mode is `HImode`.

## Risks
- This header mixes ABI policy, assembler syntax, and runtime spec strings; a change in one area can invalidate tests in another.
- The target’s endian mix is nontrivial: bits are big-endian while bytes and words are little-endian, so data-layout changes are high risk.
- Several conventions are unusual by GCC standards, including upward-growing frames, post-increment stack pushes, and non-pointer-sized DWARF addresses. Those choices make generic assumptions especially dangerous.

## Test/Build Signals
- ABI and prologue tests should validate stack growth direction, argument register usage, frame elimination, and return-address access.
- Assembler-output tests should check section directives, `@fptr(...)` symbol references, register spellings, push/pop output, and jump-table formatting.
- Debug-info tests should confirm DWARF2 is selected by default and that address-size handling matches the target’s documented model.
