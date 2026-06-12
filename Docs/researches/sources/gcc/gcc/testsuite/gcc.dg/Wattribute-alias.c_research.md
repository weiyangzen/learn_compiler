# Research: sources/gcc/gcc/testsuite/gcc.dg/Wattribute-alias.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR middle-end/81824 - Warn for missing attributes with function aliases
- It verifies that alias declarations inherit or conflict with function attributes in the way `-Wattribute-alias=2` expects.

## Important APIs/Data Structures
- Functions under test: ATTR.
- Macros driving the scenario: ATTR.
- Pragmas: GCC diagnostic push "-Wattribute-alias"; GCC diagnostic ignored "-Wattribute-alias"; GCC diagnostic pop "-Wattribute-alias".
- Attributes in play: __VA_ARGS__.

## Control Flow
- The file first declares real target functions, then alias declarations with stronger attributes, and relies on alias resolution during compilation to emit the mismatch diagnostics.
- The trailing `ifunc` resolver path is a negative test: it returns one alias but should not cause the alias-vs-resolver attribute relationship to be diagnosed.

## Dependencies
- Target gating directives make the test dependent on backend capabilities and prevent false failures on unsupported configurations.
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- These cases integrate primarily with attribute parsing, canonical type construction, alias or ifunc resolution, and diagnostic option handling.
- Diagnostic pragmas are part of the observable integration contract because the test checks suppression semantics, not just raw warning inference.

## Risks
- Attribute diagnostics are wording-sensitive and can shift when the compiler changes how it prints normalized attribute or type forms.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -Wall -Wattribute-alias=2.
- Diagnostic expectations present: warning=3, message=3.
- Extra harness controls: require-ifunc.
