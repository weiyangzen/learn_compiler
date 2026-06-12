# Research: sources/gcc/gcc/config/mcore/mcore.h

## Purpose
This header is the primary static target description for GCC’s MCore port. It defines target defaults, endianness behavior, register file layout, calling convention, stack and alignment policy, register classes, addressing constraints, assembler syntax, section behavior, trampoline size, and many ABI-facing macros that route into `mcore.cc`.

## Important APIs/Data Structures
Important definitions include:
- target identity and defaults: `TARGET_MCORE`, `TARGET_DEFAULT`, `MULTILIB_DEFAULTS`
- preprocessor builtins: `TARGET_CPU_CPP_BUILTINS()`
- data layout: `BYTES_BIG_ENDIAN`, `WORDS_BIG_ENDIAN`, `STACK_BOUNDARY`, `FUNCTION_BOUNDARY`, `BIGGEST_ALIGNMENT`
- register model: `FIRST_PSEUDO_REGISTER`, named register constants like `LK_REG`, `AP_REG`, `CC_REG`, `FP_REG`, `REGISTER_NAMES`, `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `REG_ALLOC_ORDER`
- elimination and ABI: `ELIMINABLE_REGS`, `INITIAL_ELIMINATION_OFFSET`, `FUNCTION_VALUE`, `FUNCTION_ARG_REGNO_P`, `CUMULATIVE_ARGS`, `ROUND_REG`
- register classes: `enum reg_class`, `REG_CLASS_CONTENTS`, `REGNO_REG_CLASS`, `PREFERRED_RELOAD_CLASS`, `SECONDARY_RELOAD_CLASS`
- stack/call policy: `STACK_GROWS_DOWNWARD`, `ACCUMULATE_OUTGOING_ARGS`, `TRAMPOLINE_SIZE`, `TRAMPOLINE_ALIGNMENT`
- addressing and modes: `REGNO_OK_FOR_BASE_P`, `MAX_REGS_PER_ADDRESS`, `CASE_VECTOR_MODE`, `Pmode`, `FUNCTION_MODE`
- assembler hooks: `TARGET_ASM_NAMED_SECTION`, `ASM_OUTPUT_LABELREF`, push/pop helpers, common/local symbol emission, callgraph metadata macros

The only declared shared state is `extern char * mcore_current_function_name;` and `extern long mcore_current_compilation_timestamp;`.

## Control Flow
This file has no runtime code, but it strongly shapes backend control flow:
1. GCC generic code queries macro-defined ABI and register semantics during RTL expansion and reload.
2. Many macros dispatch into `mcore.cc`, especially for elimination, reload class choice, function return, and section handling.
3. Assembler emission paths use the macros here to format labels, pushes/pops, common symbols, and jump tables.

## Dependencies
Visible dependencies on `mcore.cc` include:
- `mcore_initial_elimination_offset`
- `mcore_function_value`
- `mcore_reload_class`
- `mcore_secondary_reload_class`
- `mcore_dllexport_name_p`
- `mcore_dllimport_name_p`
- `mcore_asm_named_section`

It also depends on generic GCC macros and runtime state such as `reg_renumber`, `targetm.strip_name_encoding`, `tree` predicates, and assembler output helpers.

## Integration Points
- ABI integration with generic calls code through `FUNCTION_VALUE`, `INIT_CUMULATIVE_ARGS`, and related argument macros
- reload and register allocation through register-class definitions and `PREFERRED_RELOAD_CLASS`
- assembler output and section naming for ELF and callgraph metadata
- trampoline generation for nested functions
- target docs and multilib selection through defaults and specs

## Risks
- The file encodes many ABI invariants as macros; drift between these constants and `mcore.cc` implementations would cause backend miscompilation rather than clean failures.
- Comments note at least one known awkward area: `TARGET_8ALIGN` is forcibly enabled and tied to multilib assumptions.
- `REGNO_OK_FOR_BASE_P` and `MAX_REGS_PER_ADDRESS` strictly limit addressing forms; changing MD patterns without updating these macros could break reload.
- Callgraph metadata emission introduces extra assembler symbols and timestamped names, which can surprise tools if the format changes.
- Several comments describe historical assumptions such as `NPARM_REGS == 6`; these are easy to invalidate accidentally.

## Test/Build Signals
- Register allocation and calling-convention tests should reflect the six argument registers, return register `r2`, and stack growth/alignment rules.
- Assembler output should use MCore syntax from the macros here, including `.export`, `.long`, `.fill`, `.bss`, and label formatting.
- Nested-function tests should observe the defined trampoline size and alignment.
- Any mismatch between this header and `mcore.cc` usually surfaces as wrong-code, reload failures, or `gcc_assert` failures rather than obvious compile errors.
