# Research: sources/gcc/gcc/config/cris/cris-modes.def

## Purpose
This file defines the CRIS-specific condition-code machine modes used by GCC’s RTL and machine-description layers. Its job is to let the backend distinguish between comparisons that produce only `N/Z`, full `N/Z/V/C`, and the special negated-bit-test form.

## Important APIs/Data Structures
The important “API” is the set of `CC_MODE(...)` declarations: `CC_NZ`, `CC_NZVC`, and `CC_ZnN`. The surrounding comments are substantive and explain the semantic contract: which flags are valid in setters, which users may consume them, and how these modes interact with pre-reload `CCmode`.

## Control Flow
This file participates at machine-description generation time rather than runtime. GCC reads these mode declarations and makes them available to CRIS patterns and target hook logic. The intended flow is: compare/setter patterns and `cris_select_cc_mode` choose one of these modes, then branch and condition-code consumers in `cris.md` match only the modes they are allowed to use.

## Dependencies
The file depends on GCC’s machine-mode definition machinery and is referenced semantically by `cris.md`. The inspected `cris.md` comments and iterators explicitly cite `cris-modes.def`, and `cris_select_cc_mode` is declared in `cris-protos.h` and implemented in `cris.cc`.

## Integration Points
This file is one end of the contract between CRIS RTL patterns and the C++ backend logic. `cris.md` defines iterators and branch templates around `CC_NZ`, `CC_NZVC`, and `CC_ZnN`, while `cris.cc` chooses the active mode based on compare semantics. Any condition-code optimization or post-reload compare elimination must respect the mode rules declared here.

## Risks
Condition-code mode mismatches are a classic silent-miscompile risk. If a setter or user pattern claims the wrong mode, GCC can legally combine instructions that do not preserve the needed flags. The special `CC_ZnN` semantics are particularly easy to misuse because they encode a negated bit-test interpretation rather than a normal compare.

## Test/Build Signals
The strongest build signal in the inspected subset is `cris.md`, which references these modes extensively in iterators and branch templates. Breakage is likely to appear as recognizer-generation failures, wrong CRIS branch selection, or compare/branch miscompiles rather than isolated unit-test failures.
