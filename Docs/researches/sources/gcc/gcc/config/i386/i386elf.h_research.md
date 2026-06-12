# Research: sources/gcc/gcc/config/i386/i386elf.h

## Purpose
This header adapts the generic i386 target to ELF-based System V style environments. It selects ELF startup and teardown objects, debugger register mappings, local-label syntax, and generic ELF section/BSS handling.

## Important APIs/Data Structures
Key macros are `DEFAULT_PCC_STRUCT_RETURN`, `CPP_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `DEBUGGER_REGNO`, `TARGET_ASM_NAMED_SECTION`, `BSS_SECTION_ASM_OP`, and `ASM_OUTPUT_ALIGNED_BSS`. These macros are the interface by which GCC’s driver, debug emitter, and assembler output code learn the ELF-specific behavior.

## Control Flow
The driver expands `STARTFILE_SPEC` and `ENDFILE_SPEC` according to link mode and profiling options. During code emission, `DEBUGGER_REGNO` switches between 32-bit and 64-bit register maps, while section and BSS macros route declarations into default ELF handlers.

## Dependencies
This header depends on the base i386 configuration and on GCC generic ELF helpers such as `default_elf_asm_named_section` and `asm_output_aligned_bss`. It also relies on debugger map arrays declared in the broader x86 backend.

## Integration Points
Subtargets that use ELF and the i386 backend can include this file to get a standard baseline before layering OS-specific specs on top. It connects driver specs, assembler section selection, and debugger register numbering with the common x86 backend.

## Risks
Startup-file and structure-return defaults are ABI-sensitive; mismatches can break linking or cross-compiler interoperability. The `DEBUGGER_REGNO` split also means multilib configurations must stay synchronized with the actual debug register maps.

## Test/Build Signals
Successful linking of non-shared, shared, and profiling builds is the main signal for the spec strings. Debug-info tests and BSS/section layout tests provide useful coverage for the other macros.
