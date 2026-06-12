# Research: sources/gcc/gcc/defaults.h

## Purpose
`defaults.h` supplies fallback definitions for a wide range of GCC target macros when a target's `tm.h` does not override them. It is a central compatibility layer for assembler syntax, ELF/weak-symbol capabilities, DWARF and EH conventions, scalar type defaults, pointer sizing, stack alignment, runtime capabilities, and numerous backend policy knobs.

## Important APIs/data structures
- This file is macro-only; its "APIs" are fallback target macros such as:
  - Assembler emission macros: `ASM_OUTPUT_ASCII`, `ASM_OUTPUT_LABEL`, `ASM_OUTPUT_WEAK_ALIAS`, `ASM_OUTPUT_TYPE_DIRECTIVE`, `ASM_OUTPUT_SIZE_DIRECTIVE`.
  - Capability macros: `SUPPORTS_WEAK`, `SUPPORTS_ONE_ONLY`, `SUPPORTS_DISCRIMINATOR`, `TARGET_SUPPORTS_WEAK`.
  - DWARF/EH defaults: `DWARF_FRAME_REGISTERS`, `DWARF_CIE_DATA_ALIGNMENT`, `DWARF2_ADDR_SIZE`, `EH_FRAME_SECTION_NAME`, `EH_RETURN_DATA_REGNO`.
  - Type-size/name defaults: `INT_TYPE_SIZE`, `LONG_LONG_TYPE_SIZE`, `SIZE_TYPE`, `PTRDIFF_TYPE`, `INTMAX_TYPE`, stdint-family fallbacks.
  - ABI/runtime policy defaults such as `POINTER_SIZE`, `PIC_OFFSET_TABLE_REGNUM`, stack-checking parameters, branch/move ratio heuristics, and PIE/stack-protection defaults.

## Control flow
There is no runtime control flow; the file is a layered preprocessor decision tree. The general pattern is:
1. Check whether a target already defined a macro.
2. If not, define a conservative or conventional default.
3. Sometimes branch again based on other capability macros, e.g. `HAVE_GAS_WEAKREF`, `INCOMING_RETURN_ADDR_RTX`, or word-size endian assumptions.

Some macros expand to code blocks that participate in backend emission at runtime, such as `ASM_OUTPUT_ASCII` and symbol-definition helpers. Others simply establish constants used throughout target-independent code.

## Dependencies
- Depends on broad GCC target macro context from included machine headers.
- Many defaults reference other macros or helper functions expected elsewhere, such as `assemble_name`, `targetm.asm_out.internal_label`, `BITS_PER_UNIT`, `UNITS_PER_WORD`, and register-number mapping macros.

## Integration points
- Included from target-configuration paths so backend code can rely on a full macro surface even when ports define only a subset.
- Directly shapes assembly output, DWARF generation, exception handling metadata, ABI-visible scalar types, and optimizer heuristics.
- Provides defaults that front ends and middle-end code later turn into user-visible type properties (`size_t`, `ptrdiff_t`, `wchar_t`, integer widths).

## Risks
- Because it fills in missing target behavior, an incorrect default can silently produce target-specific miscompilations, ABI mismatches, or malformed assembly/debug info.
- The file is enormous and highly coupled; changing one fallback can affect many ports that never overrode it.
- Macro code blocks are difficult to type-check until instantiated in specific backend contexts.

## Test/build signals
- Build failures on unsupported targets are a primary signal when fallback macros are incomplete.
- Broad GCC regression coverage across many architectures is the practical test bed for this header.
- The dense explanatory comments act as maintenance guidance for when a target should override a default instead of inheriting it.
