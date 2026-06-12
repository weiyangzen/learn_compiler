# Research: sources/gcc/gcc/config/aarch64/aarch64-coff.h

## Purpose
This header provides COFF-specific target configuration overrides for the AArch64 backend. It adjusts ABI-visible C type definitions and assembler emission macros so GCC can target an AArch64 COFF environment with the expected symbol, section, alignment, and common-block syntax.

## Important APIs/Data Structures
- `LOCAL_LABEL_PREFIX` is reset to `"."` for COFF-style local labels.
- `SIZE_TYPE`, `PTRDIFF_TYPE`, and `LONG_TYPE_SIZE` override core frontend/backend type assumptions, selecting LLP64-like properties (`size_t`/`ptrdiff_t` as `long long`, `long` as 32 bits).
- `ASM_GENERATE_INTERNAL_LABEL` formats internal labels using the local prefix and numeric suffix.
- `ASM_OUTPUT_ALIGN`, `ASM_OUTPUT_COMMON`, `ASM_OUTPUT_LOCAL`, and `ASM_OUTPUT_SKIP` define how alignment directives, common symbols, local common symbols, and zero-fill padding are printed.
- Section-selection macros such as `TEXT_SECTION_ASM_OP`, `DATA_SECTION_ASM_OP`, `BSS_SECTION_ASM_OP`, `CTORS_SECTION_ASM_OP`, `DTORS_SECTION_ASM_OP`, and `GLOBAL_ASM_OP` provide the assembler spellings consumed by generic GCC assembly output paths.
- `SUPPORTS_INIT_PRIORITY` is forced to `0`, disabling init-priority support for this configuration.

## Control Flow
This file has no runtime control flow; it is a macro override layer. GCC target configuration includes it so later generic code-generation paths expand these macros while emitting assembly or querying target ABI properties. In practice, code that would otherwise use ELF-oriented defaults ends up using COFF-specific type sizes, label syntax, and section directives once this header is active.

## Dependencies
- Depends on GCC's target macro interface: generic code must reference these names for the overrides to take effect.
- Uses assembler helper functions/macros like `assemble_name`, `asm_fprintf`, and format constants such as `HOST_WIDE_INT_PRINT_UNSIGNED`.
- Assumes surrounding target configuration has already selected the AArch64 backend and COFF object format.

## Integration Points
- Frontend-visible C type layout changes from `SIZE_TYPE`, `PTRDIFF_TYPE`, and `LONG_TYPE_SIZE` feed into ABI compatibility, diagnostics, and layout decisions across the compiler.
- Assembly output code in the backend and generic varasm layer consumes the `ASM_OUTPUT_*` and section macros directly.
- Object-format support code elsewhere must agree with the disabled init-priority support and COFF section naming chosen here.

## Risks
- ABI macros here are high-impact: a wrong `LONG_TYPE_SIZE` or pointer-difference type would silently create binary incompatibility with the intended COFF runtime environment.
- The comment notes that unconditional `long long` definitions break strict C90/ANSI modes for an LLP64 ABI; that technical debt is explicitly acknowledged in the file.
- Assembler directive spellings are object-format-specific. Reusing ELF expectations with these COFF macros, or vice versa, would produce assembler/linker failures rather than localized frontend errors.

## Test/Build Signals
- Successful AArch64 COFF bootstrap/builds and assembler/linker round-trips are the primary signal.
- ABI-focused tests around `sizeof(long)`, `sizeof(size_t)`, and `sizeof(ptrdiff_t)` are important because those properties are directly overridden here.
- Assembly scan tests that inspect `.comm`, `.lcomm`, `.space`, `.align`, section names, and `.global` output provide targeted coverage of the macro layer.
