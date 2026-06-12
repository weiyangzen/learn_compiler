# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/za_state_1.c

## Purpose
This file is a frontend diagnostics test for ZA-sharing type attributes. It exercises `[[arm::in]]`, `[[arm::out]]`, `[[arm::inout]]`, `[[arm::preserves]]`, and keyword aliases to make sure GCC treats state-sharing annotations as part of function type compatibility, rejects malformed arguments, and diagnoses contradictory combinations.

## Important APIs/Data Structures
- The attribute surface under test is `[[arm::inout("za")]], [[arm::preserves("za")]], [[arm::in("za", "za"), arm::in("za")]], [[arm::out("za", "za"), arm::out("za")]], [[arm::inout("za", "za"), arm::inout("za")]], [[arm::preserves("za", "za"), arm::preserves("za")]], [[arm::in]], [[arm::in()]], and 13 more`.
- Coverage spans plain declarations, definitions, function pointers, typedefs, and struct members, so the file probes both direct function types and embedded callback signatures.
- The source encodes `45` expected errors, `2` warnings, and `7` xfail-marked expectations tied to PR122483.

## Control Flow
There is no runtime path. The file is a linear sequence of declarations and redeclarations arranged into themes: matching vs conflicting shared/preserved declarations, replicated state strings, invalid attribute arguments, mixed state kinds, contradictions on the same declaration, and keyword/attribute interoperability. DejaGnu validates the compiler's diagnostics at each marked line.

## Dependencies
- No headers are required; all behavior is in the parser and type checker.
- The only harness dependency is DejaGnu's inline `dg-error`/`dg-warning` expectation mechanism.

## Integration Points
Integration is squarely in GCC's Arm attribute parsing and function-type compatibility logic. This file is important because later SME lowering assumes the frontend has already built consistent state-annotated types.

## Risks
Many expectations are wording-sensitive and some are xfailed, so test maintenance is coupled to diagnostic text and known bugs. The file proves rejection/acceptance decisions but does not cover generated code or interprocedural propagation beyond type formation.

## Test/Build Signals
- Diagnostic expectations: 45 errors, 2 warnings, 0 messages, 0 `dg-bogus` guards, and 7 xfail markers.
- Build-shaping options are embedded in the source via `// { dg-options "" }`.
