# Research: sources/gcc/gcc/config/i386/bsd.h

## Purpose
Defines BSD-flavored assembler syntax conventions for the i386 backend, especially symbol formatting, pseudo-ops, alignment, common blocks, and local label generation.

## Important APIs/Data Structures
- Macros like `ASM_BYTE`, `ASM_SHORT`, `ASM_LONG`, `ASM_QUAD`
- Emission helpers `ASM_OUTPUT_SKIP`, `ASM_OUTPUT_COMMON`, `ASM_OUTPUT_LOCAL`, `ASM_OUTPUT_ALIGN`
- `ASM_GENERATE_INTERNAL_LABEL`
- `USER_LABEL_PREFIX "_"`, `LPREFIX "L"`

## Control Flow
There are no C functions. GCC's generic assembly output code expands these macros while emitting target assembly, so the effective control flow is driven by the compiler backend's emission paths.

## Dependencies
Relies on generic GCC assembly-output helpers such as `assemble_name`, `fprintf`, `HOST_WIDE_INT_PRINT_UNSIGNED`, and optionally `HAVE_GAS_LCOMM_WITH_ALIGNMENT`.

## Integration Points
This header plugs directly into backend assembly emission for BSD-like object formats and assemblers. Other OS-specific headers can build on or override these syntax conventions.

## Risks
These macros are deeply coupled to assembler syntax expectations. Small formatting mistakes can break all emitted assembly. The 32-bit caveat on `ASM_QUAD` also shows cross-mode sensitivity.

## Test/Build Signals
Target assembly tests are the main signal: common symbol emission, alignment directives, local labels, and symbol prefixes should match BSD assembler expectations.
