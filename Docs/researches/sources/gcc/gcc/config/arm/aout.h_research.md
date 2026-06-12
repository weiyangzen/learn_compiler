# Research: sources/gcc/gcc/config/arm/aout.h

## Purpose
`aout.h` defines ARM target assembler/output conventions for a.out-style environments. It supplies register names, label conventions, section directives, jump-table emission, alignment behavior, and common/BSS emission helpers tailored to older assemblers.

## Important APIs/data structures
- Defines section switches such as `TEXT_SECTION_ASM_OP`, `DATA_SECTION_ASM_OP`, and `BSS_SECTION_ASM_OP`.
- Defines naming conventions through `REGISTER_PREFIX`, `USER_LABEL_PREFIX`, `LOCAL_LABEL_PREFIX`, `GLOBAL_ASM_OP`, and `ASM_GENERATE_INTERNAL_LABEL`.
- Provides large register-name tables through `REGISTER_NAMES`, `ADDITIONAL_REGISTER_NAMES`, and `OVERLAPPING_REGISTER_NAMES`.
- Defines control-flow data emission through `ASM_OUTPUT_ADDR_VEC_ELT` and `ASM_OUTPUT_ADDR_DIFF_ELT`, with separate ARM, Thumb-1, and Thumb-2 behavior.
- Provides output helpers `ASM_OUTPUT_ASCII`, `ASM_OUTPUT_SKIP`, `ASM_OUTPUT_ALIGN`, `ASM_OUTPUT_COMMON`, `ASM_OUTPUT_ALIGNED_LOCAL`, `ASM_OUTPUT_ALIGNED_BSS`, `ASM_COMMENT_START`, and `SET_ASM_OP`.

## Control flow
- This header contributes no runtime execution, but final assembly emission flows through its macros whenever GCC writes sections, symbols, jump tables, alignment directives, local commons, or assembler comments for this target configuration.
- `ASM_OUTPUT_ADDR_DIFF_ELT` contains the most complex branching, selecting different relocation/encoding forms based on `TARGET_ARM`, `TARGET_THUMB1`, `TARGET_THUMB2`, `flag_pic`, `optimize_size`, and the mode of the table body.

## Dependencies
- Relies on GCC's final emission layer providing helpers such as `asm_fprintf`, `assemble_name`, `switch_to_section`, and `asm_output_aligned_bss`.
- Depends on target-state macros like `TARGET_ARM`, `TARGET_THUMB1`, `TARGET_THUMB2`, `flag_pic`, and `FIRST_VFP_REGNUM`.
- Assumes ARM-specific helper macros such as `ARM_DECLARE_FUNCTION_NAME` and `ASM_OUTPUT_FUNCTION_LABEL` exist elsewhere.

## Integration points
- Serves as the assembler-format contract between the ARM backend and old a.out-style assemblers.
- The register-name tables must stay consistent with the backend register numbering used in RTL and debug output.
- Jump-table emission logic here must match the code generation strategy for ARM and Thumb table branches.

## Risks
- The file explicitly carries compatibility hacks for limited assemblers, including the comment that local common emission via `.space` is "bad practice"; that path is fragile by design.
- Jump-table emission is highly mode- and PIC-sensitive, so small formatting mistakes can break code generation only for narrow target combinations.
- Register naming must align with overlapping VFP/NEON naming conventions, including placeholder `?xx` names used to preserve spacing.

## Test/build signals
- Signals include successful assembly of ARM, Thumb-1, and Thumb-2 outputs and correct execution of switch/jump-table code under PIC and non-PIC modes.
- Legacy assembler compatibility tests are particularly relevant because several macros are written specifically around assembler limitations.
