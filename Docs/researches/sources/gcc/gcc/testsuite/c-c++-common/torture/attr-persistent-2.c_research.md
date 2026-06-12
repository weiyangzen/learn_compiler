# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/attr-persistent-2.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets section-placement attributes and the resulting runtime/linker-visible behavior.
- Most of the effective test logic is delegated through preprocessor inclusion rather than local executable code.

## Important APIs/Data Structures
- The file exposes little local API surface; its main interface is through testsuite directives and any included sibling source fragments.

## Control Flow
- Control flow is mostly preprocessor-driven: the translation unit sets directives/macros and then includes other source fragments.

## Dependencies
- Local includes: `attr-persistent-main.inc` (also listed).
- Target/harness gating appears via directives such as `dg-require-effective-target persistent`; `dg-skip-if "data LMA != VMA" { msp430-*-*`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-require-effective-target persistent`; `dg-skip-if "data LMA != VMA" { msp430-*-*`; `dg-options "-fdata-sections -save-temps"`; `dg-final { scan-assembler ".section\t.persistent.var_persistent,\"aw\"\n"`.
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-assembler ".section\t.persistent.var_persistent,\"aw\"\n"`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fdata-sections -save-temps"`.
- Post-build checks: `dg-final { scan-assembler ".section\t.persistent.var_persistent,\"aw\"\n"`.
- Environment gating: `dg-require-effective-target persistent`; `dg-skip-if "data LMA != VMA" { msp430-*-*`.
