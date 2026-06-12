# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/za_state_2.c

## Purpose
This file focuses on `[[arm::new("za")]]` semantics. It checks when a new ZA scope may be declared, redeclared, or defined; how it conflicts with sharing attributes; where it is illegal on variables or typedefs; how it composes with streaming attributes; and how GCC rejects SME state annotations under `+nosme`.

## Important APIs/Data Structures
- Important attributes are `[[arm::new("za")]], [[arm::inout("za")]], [[arm::in("za")]], [[arm::out("za")]], [[arm::preserves("za")]], [[arm::streaming]], [[arm::streaming_compatible]]`.
- The file contains `17` expected errors and `2` warnings, plus `2` `dg-bogus` guards that ensure the wrong diagnostic does not appear.
- Both declaration-order effects and target-feature gating are part of the API contract being tested.

## Control Flow
The source is organized as a diagnostic matrix rather than executable code. It first checks harmless redeclarations of `new("za")`, then late-attribute application after a definition, then conflicts against `in`/`out`/`inout`/`preserves`, then misuse on non-function entities, then compatibility with `streaming` and `streaming_compatible`, and finally a `+nosme` section that must reject any function definition carrying SME state.

## Dependencies
- No helper headers are used.
- `#pragma GCC target "+nosme"` is the main external dependency because it switches the frontend feature set mid-file.

## Integration Points
This integrates attribute parsing, definition-vs-declaration bookkeeping, and target feature availability checks. It guards the semantic rules that the backend later relies on when generating new ZA scopes.

## Risks
Like other diagnostic-only files, it is sensitive to message wording and exact conflict rules. It does not verify how successful `new("za")` annotations are lowered at codegen time; that coverage lives in later `za_state_4+` files.

## Test/Build Signals
- Target pragmas present: `#pragma GCC target "+nosme"`.
- Diagnostic expectations: 17 errors, 2 warnings, 0 messages, 2 `dg-bogus` guards, and 6 xfail markers.
- Build-shaping options are embedded in the source via `// { dg-options "" }`.
