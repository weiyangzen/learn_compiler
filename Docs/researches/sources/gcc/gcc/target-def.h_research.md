# Research: sources/gcc/gcc/target-def.h

## Purpose

`target-def.h` supplies default target hook initializers for a generic GCC backend. It fills in standard assembler directives, constructor/destructor emission helpers, and fallback target-hook wiring so a target can inherit common behavior and override only the pieces it needs.

## Important APIs/data structures

- Default assembler directive macros such as `TARGET_ASM_ALIGNED_HI_OP`, `TARGET_ASM_ALIGNED_SI_OP`, `TARGET_ASM_UNALIGNED_*`, and the pointer-sized variants `TARGET_ASM_*_PSI_OP`, `PDI_OP`, and `PTI_OP`.
- Aggregate initializer macros `TARGET_ASM_ALIGNED_INT_OP` and `TARGET_ASM_UNALIGNED_INT_OP`, which package per-width directives into arrays/struct initializers consumed by target hook tables.
- Conditional defaulting of `TARGET_ASM_CONSTRUCTOR` and `TARGET_ASM_DESTRUCTOR` to helpers like `default_ctor_section_asm_out_constructor`, `default_named_section_asm_out_constructor`, and `default_asm_out_constructor`.
- Capability default `TARGET_HAVE_CTORS_DTORS` and EH frame default `TARGET_TERMINATE_DW2_EH_FRAME_INFO`.
- Convenience macro `TARGET_GNU_ATTRIBUTES(NAME, ...)`, which builds a GNU-scoped attribute table from `attribute_spec` and `scoped_attribute_specs`.

## Control flow

The file is entirely macro-driven. It chooses defaults based on target configuration macros such as `OBJECT_FORMAT_ELF`, `CTORS_SECTION_ASM_OP`, `TARGET_ASM_NAMED_SECTION`, `USE_COLLECT2`, `EH_FRAME_SECTION_NAME`, and `ASM_OUTPUT_DEF`. At the end it includes `target-hooks-def.h`, `hooks.h`, `targhooks.h`, and `insn-target-def.h`, which consume the macros and expand them into the final hook tables and declarations used by backend code.

## Dependencies

- Relies on target configuration macros established before inclusion, typically from target headers and `tm.h`.
- Uses helper declarations and structures from `target-hooks-def.h`, `hooks.h`, `targhooks.h`, and `insn-target-def.h`.
- The constructor/destructor defaults depend on helper functions defined elsewhere in GCC backend support code.

## Integration points

- Acts as a canonical include for backend files that need a populated `gcc_target` default definition.
- Bridges legacy target macros and the newer hook system by translating compile-time target capabilities into hook initializer entries.
- Supports attribute processing through `TARGET_GNU_ATTRIBUTES`, letting targets define attribute tables in the same defaulting layer.

## Risks

- Inclusion order matters; several comments note that some macros may be defined in OS headers included before this file, so missing `#ifndef` guards around target overrides would produce inconsistent defaults.
- Targets that implicitly rely on ELF or named-section behavior can get incorrect assembler hooks if prerequisite macros are absent or mis-set.
- Since this file mostly installs macros, mistakes often surface later in generated hook tables rather than at the point of definition.

## Test/build signals

- Backend compile success indicates that the chosen macro defaults produce a coherent hook table for the active target.
- Targets with and without ELF, `collect2`, named sections, or explicit constructor/destructor support exercise different branches in this header.
- Attribute-heavy targets provide an additional signal path through `TARGET_GNU_ATTRIBUTES` and the included hook-definition machinery.
