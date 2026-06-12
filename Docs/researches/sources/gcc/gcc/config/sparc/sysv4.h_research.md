# Research: sources/gcc/gcc/config/sparc/sysv4.h

## Purpose
This header customizes the generic SPARC target for a System V.4 environment. Its role is narrow but ABI-critical: it overrides type definitions, assembler specs, pseudo-op spellings, section directives, and profiling symbol naming so GCC emits assembly that matches the SPARC/SVR4 toolchain rather than a generic ELF/SVR4 dialect.

## Important APIs/Data Structures
- `SIZE_TYPE` and `PTRDIFF_TYPE` are redefined to depend on `TARGET_ARCH64`, preserving 32-bit versus 64-bit ABI C type widths.
- `ASM_SPEC` adds PIC handling with `-K PIC` and forwards CPU selection through `%(asm_cpu)`.
- Output macros such as `STRING_ASM_OP`, `COMMON_ASM_OP`, `SKIP_ASM_OP`, `TYPE_OPERAND_FMT`, `ASM_OUTPUT_CASE_LABEL`, and `ASM_OUTPUT_DEF` define the exact assembler syntax GCC must emit.
- Section-switching macros `TEXT_SECTION_ASM_OP`, `DATA_SECTION_ASM_OP`, `BSS_SECTION_ASM_OP`, `READONLY_DATA_SECTION_ASM_OP`, `INIT_SECTION_ASM_OP`, `FINI_SECTION_ASM_OP`, `CTORS_SECTION_ASM_OP`, and `DTORS_SECTION_ASM_OP` map generic section intents onto SPARC/SVR4 directives.
- `ASM_OUTPUT_ALIGNED_BSS` is redirected to `asm_output_aligned_bss`.

## Control Flow
This file works entirely by override. It first undefines generic macros inherited from the surrounding target configuration, then replaces them with SVR4/SPARC-specific spellings. When GCC later asks to emit strings, common symbols, aliases, case labels, or section changes, the redefined macros execute instead of the generic versions.

The main behavior fork is PIC handling in `ASM_SPEC`: if the driver enables `-fpic`, `-fPIC`, `-fpie`, or `-fPIE`, the assembler gets `-K PIC`. Everything else is static text substitution that affects final assembly emission.

## Dependencies
- Depends on `TARGET_ARCH64` and `FPIE_OR_FPIC_SPEC` being established by the surrounding SPARC target configuration.
- Calls generic GCC output helpers such as `ASM_OUTPUT_ALIGN`, `targetm.asm_out.internal_label`, `assemble_name`, and `asm_output_aligned_bss`.
- Assumes SVR4/ELF section and pseudo-op handling in the assembler and linker.

## Integration Points
- Integrates directly with the SPARC base target by redefining macros that `sparc.h` or generic ELF support would otherwise supply.
- Affects emitted `.ctors`/`.dtors` flags, which matters to the dynamic linker for shared-library relocation semantics.
- Changes the profiling call target from the generic `mcount` to `*_mcount`, which must match the system runtime.

## Risks
- These overrides are purely textual macros, so syntax mistakes would only appear at assembly time.
- Section-flag changes for `.ctors` and `.dtors` affect runtime relocatability; incorrect flags would create loader failures or text-relocation issues.
- The alias syntax in `ASM_OUTPUT_DEF` is intentionally non-generic (`SYM1 = SYM2`), so sharing this fragment with the wrong assembler would break builds.

## Test/Build Signals
- A correct build should show `.asciz`, `.common`, `.skip`, and `symbol = symbol` forms in emitted assembly rather than generic ELF spellings.
- PIC builds should pass `-K PIC` to the assembler.
- Shared-library and constructor/destructor tests are the strongest signals because this file explicitly changes writable section attributes and init/fini section names.
