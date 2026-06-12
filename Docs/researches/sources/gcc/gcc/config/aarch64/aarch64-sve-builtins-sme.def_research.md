# Research: sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-sme.def

## Purpose
This file is the declarative inventory of SME intrinsics. It does not implement behavior directly; instead, it enumerates builtin names, associated shapes, type families, group suffix families, predication styles, floating-point mode requirements, and architectural extension gates. It is the source-of-truth table for which SME builtins GCC should expose.

## Important APIs/Data Structures
- The core interface is macro-based:
  - `DEF_SME_FUNCTION` and `DEF_SME_FUNCTION_GS` for non-ZA SME functions.
  - `DEF_SME_ZA_FUNCTION` and `DEF_SME_ZA_FUNCTION_GS` for ZA-related forms.
  - `*_FPM` variants carry floating-point mode information for mfloat8/fp8 families.
- `REQUIRED_EXTENSIONS` is repeatedly redefined to annotate each block with feature requirements such as `streaming_compatible (AARCH64_FL_SME)`, `streaming_only (AARCH64_FL_SME2)`, `AARCH64_FL_SME_I16I64`, `AARCH64_FL_SME_F64F64`, `AARCH64_FL_SME2p1`, `AARCH64_FL_SME_LUTv2`, and fp8-related feature flags.
- The file groups declarations by capability tiers:
  - baseline SME state/count/ZA forms;
  - streaming-only ZA arithmetic and memory operations;
  - SME2 tuple/slice and LUT operations;
  - SME2.1 `svreadz`/slice-zero additions;
  - LUTv2 ZT write forms;
  - fp8 and bfloat16/f16 specialized families.

## Control Flow
The control flow is entirely preprocessor-driven. A consumer defines the `DEF_*` macros, includes this file, and receives one callback per intrinsic declaration. Different inclusions can therefore reuse the same declaration table to generate different artifacts, such as builtin metadata records, registration tables, or documentation-oriented structures.

Within the file, the only sequencing logic is block organization through `REQUIRED_EXTENSIONS`. Each block changes the architectural gate and then lists the intrinsics that should inherit it until the macro is undefined and replaced.

## Dependencies
- It assumes macro contracts established by the including file, especially the various `DEF_SME_*` macros.
- It depends on shape names from `aarch64-sve-builtins-shapes.h` and type/group/predicate names from the broader SVE/SME builtin metadata system.
- It is semantically paired with implementation registrations in `aarch64-sve-builtins-sme.cc` and declarations in `aarch64-sve-builtins-sme.h`.

## Integration Points
- This file is the bridge between abstract shape/type taxonomy and concrete SME builtin exposure.
- The same intrinsic name can appear multiple times with different type groups or feature gates, which allows the framework to build overloaded families whose legal forms depend on target features.
- Comments in the SME2 section explain a notable integration trick: some `d_za` entries exist only to provide C overload points that later resolve to integer or floating-point implementations with different architecture requirements.

## Risks
- Macro tables are easy to extend incorrectly. A wrong shape, type group, or `REQUIRED_EXTENSIONS` block can expose a builtin with the wrong signature or on the wrong architecture.
- Duplicate names are intentional in many places. That makes accidental duplication hard to distinguish from correct overload-family construction.
- Feature-gated overloads are particularly fragile for forms split across integer, floating-point, and fp8 requirements. A misclassified declaration could create ambiguous overloads or silently missing forms.
- Because behavior is not local to this file, debugging often requires correlating a failing intrinsic across shape logic, definition-table expansion, and implementation registration.

## Test/Build Signals
- Inclusion-driven code generation is the main build signal: if consumer macros and table entries diverge, compile failures usually appear quickly.
- The breadth of `REQUIRED_EXTENSIONS` blocks indicates that architecture-feature tests are essential. Effective validation requires target-specific ACLE tests that check both presence and absence of each intrinsic family under the right SME/SME2/SME2.1/fp8 combinations.
- There are no executable tests or assertions here; correctness is inferred from successful table expansion and from downstream compiler tests exercising the declared intrinsics.
