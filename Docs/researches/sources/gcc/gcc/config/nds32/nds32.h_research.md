# Research: sources/gcc/gcc/config/nds32/nds32.h

## Purpose
`nds32.h` is the target configuration header for GCC’s Andes NDS32 port. It defines the architectural contract that the rest of the backend follows: register numbering, ABI rules, code-model predicates, alignment and storage constraints, register classes, stack and calling-convention macros, assembler syntax, jump-table policy, builtin enumeration, and target-specific data structures shared with `nds32.cc`. In practice, it is the static policy layer for the port.

## Important APIs/data structures
- Symbol/reference helpers:
  - `NDS32_SYMBOL_FLAG_RODATA`
  - `NDS32_SYMBOL_REF_RODATA_P(x)`
  These carry section information into RTL symbol references.
- Backend classification enums:
  - `enum nds32_relax_insn_type`
  - `enum nds32_expand_result_type`
  - `enum nds32_16bit_address_type`
- Calling-convention and register-layout macros:
  - `NDS32_MAX_GPR_REGS_FOR_ARGS`, `NDS32_MAX_FPR_REGS_FOR_ARGS`
  - `NDS32_GPR_ARG_FIRST_REGNUM`, `NDS32_FPR_ARG_FIRST_REGNUM`
  - `NDS32_GPR_RET_FIRST_REGNUM`, `NDS32_FPR_RET_FIRST_REGNUM`
  - `NDS32_FIRST_GPR_REGNUM`, `NDS32_LAST_GPR_REGNUM`
  - `NDS32_FIRST_FPR_REGNUM`, `NDS32_LAST_FPR_REGNUM`
  - argument-fit and alignment helpers such as `NDS32_NEED_N_REGS_FOR_ARG`, `NDS32_AVAILABLE_REGNUM_FOR_GPR_ARG`, `NDS32_ARG_ENTIRE_IN_GPR_REG_P`, and related FPR forms.
- Per-function/shared backend data:
  - `struct machine_function`
  - `typedef struct { unsigned int gpr_offset; unsigned int fpr_offset; } nds32_cumulative_args`
- ISR modeling:
  - `NDS32_N_ISR_VECTORS`
  - `enum nds32_isr_category`
  - `enum nds32_isr_save_reg`
  - `enum nds32_isr_nested_type`
  - `struct nds32_isr_info`
- Builtin catalog:
  - `enum nds32_builtins`
  It enumerates barriers, system register accessors, DSP operations, atomics/unaligned helpers, and target control builtins.
- Target policy macros for ISA, CPU pipeline, code model, ABI, endianness, register usage, register classes, stack layout, address forms, section syntax, debugging, and jump table behavior.
- Hook-facing macros tie generic GCC interfaces to NDS32-specific routines defined elsewhere, such as `DATA_ALIGNMENT`, `LOCAL_ALIGNMENT`, `DYNAMIC_CHAIN_ADDRESS`, `RETURN_ADDR_RTX`, `USE_LOAD_POST_INCREMENT`, and `CASE_VECTOR_SHORTEN_MODE`.

## Control flow
- The header does not execute runtime logic directly, but it steers control flow across the backend by defining predicates and macros that later branches depend on.
- Front-end and driver option expansion is shaped by `OPTION_DEFAULT_SPECS`, `CC1_SPEC`, `ASM_SPEC`, and `MULTILIB_DEFAULTS`, which influence how user options are normalized before backend compilation proper starts.
- ABI and ISA branching is encoded by macros such as `TARGET_ISA_V2`, `TARGET_ISA_V3`, `TARGET_ISA_V3M`, `TARGET_HARD_FLOAT`, `TARGET_SOFT_FLOAT`, `TARGET_CMODEL_SMALL`, and `TARGET_GP_DIRECT`. Backend code uses these as the main decision points for argument passing, register availability, and relocation strategy.
- Stack and argument flow is pre-modeled through register-counting and alignment macros. Hooks in `nds32.cc` call these macros to determine whether values are fully register passed, partially register passed, or stack passed, and to select the correct aligned register number.
- Register allocation flow is constrained by `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `REG_ALLOC_ORDER`, `REG_CLASS_CONTENTS`, `REGNO_OK_FOR_BASE_P`, and `REGNO_OK_FOR_INDEX_P`, which bound what IRA/LRA may choose and how addresses may be formed.
- Assembly output flow is shaped by syntax macros like `ASM_OUTPUT_ADDR_VEC_ELT`, `ASM_OUTPUT_ADDR_DIFF_ELT`, `ASM_OUTPUT_CASE_LABEL`, `ASM_OUTPUT_CASE_END`, `ASM_OUTPUT_ALIGN`, and naming tables like `REGISTER_NAMES` and `OVERLAPPING_REGISTER_NAMES`.

## Dependencies
- GCC’s machine-description and target-macro framework: this header assumes GCC will consume these `#define` contracts when building the NDS32 port.
- Backend implementation in `nds32.cc`, which provides the functions referenced by many macros and relies on the constants, enums, and structures declared here.
- Toolchain/assembler expectations for NDS32 syntax, including directives like `.text`, `.data`, `.section .bss`, `.align`, jump-table forms, ABI tags, and register naming conventions.
- Configuration-time defines such as `TARGET_ARCH_DEFAULT`, `TARGET_ELF`, `TARGET_BIG_ENDIAN_DEFAULT`, and `TARGET_DEFAULT_RELAX`, which tailor default ABI/code-model behavior.
- GCC register-allocation and debug/unwind machinery, which consumes register counts, class masks, DWARF register mapping macros, return-address rules, and frame layout constants from this header.

## Integration points
- The header is the main static interface between GCC generic target machinery and NDS32-specific implementations. Most `TARGET_*` bindings in `nds32.cc` are only coherent because this header declares the register file, ABI, and memory/addressing model they assume.
- The command driver and assembler invocation path integrate through `OPTION_DEFAULT_SPECS`, `CC1_SPEC`, `ASM_SPEC`, and multilib defaults.
- Register allocation, reload, and address validation integrate through register-class masks, fixed/call-used bitmaps, allocation order, and address-register predicates.
- The function ABI integrates through stack boundary macros, argument-register macros, return-value register macros, `CUMULATIVE_ARGS`, and exception-handling register definitions.
- Debug/unwind support integrates through `INCOMING_RETURN_ADDR_RTX`, `DWARF_FRAME_RETURN_COLUMN`, `DEBUGGER_REGNO`, and `DWARF2_*` capability macros.
- Assembly consumers integrate through register-name tables, comment syntax, section directives, label formatting, jump-table formatting, and alignment conventions.

## Risks
- Many invariants are encoded as preprocessor macros rather than typed code. Small edits can have wide effects and are hard to trace because they alter backend behavior indirectly.
- The register-file description must remain consistent across `FIRST_PSEUDO_REGISTER`, fixed/call-used arrays, class contents, register names, overlapping FPR aliases, and debug mappings. Drift in any one of these can cause allocator or assembler breakage.
- ABI-sensitive macros such as argument register selection, double-word alignment, and return-register choices are easy to change incorrectly and can silently produce incompatible binaries.
- Option-spec strings (`OPTION_DEFAULT_SPECS`, `ASM_SPEC`) are brittle. A typo or stale option mapping can make the compiler driver and assembler disagree about ISA/FPU/ABI state.
- The header mixes architectural policy for multiple ISA families, code models, and reduced-register modes. Unclear interactions, especially around V3M/reduced registers/hard-float, can lead to backend assumptions that only fail in niche configurations.

## Test/build signals
- Build signals include successful preprocessing/compilation of the NDS32 backend with all referenced macros, enums, and structures available to the rest of GCC.
- Integration signals include coherent option propagation from GCC driver to assembler, correct register naming in emitted assembly, and stable register-class behavior during IRA/LRA.
- Practical validation should compile targeted cases that exercise:
  - reduced-register vs full-register configurations
  - big-endian vs little-endian targets
  - small/medium/large code models
  - hard-float vs soft-float ABI selection
  - jump-table generation, alignment, and DWARF unwind metadata
- Failures tied to this header often appear as compile-time assertion issues, invalid register-class choices, malformed assembler output, or ABI mismatches rather than localized runtime crashes.
