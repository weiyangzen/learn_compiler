# Research: sources/gcc/gcc/config/rs6000/rs6000-modes.def

## Purpose
`rs6000-modes.def` defines RS/6000-specific machine modes that extend GCC's generic mode tables for this target. Its main role is to establish PowerPC-specific floating-point, condition-code, vector, partial-integer, and opaque modes in an ordering that preserves correct machine-independent widening behavior, especially around IBM extended double versus IEEE 128-bit arithmetic.

## Important APIs and Data Structures
- The file is declarative and consists of mode-definition macros rather than functions.
- `FLOAT_MODE (KF, 16, ieee_quad_format)`, `FLOAT_MODE (TF, 16, ieee_quad_format)`, and `FLOAT_MODE (IF, 16, ibm_extended_format)` define the target's three 128-bit floating modes.
- `CC_MODE (CCUNS)`, `CC_MODE (CCFP)`, and `CC_MODE (CCEQ)` define RS/6000-specific condition-code modes used to distinguish unsigned/logical compares, floating-point compares, and compare-of-compare results.
- `VECTOR_MODES` and `VECTOR_MODE` entries define VMX/VSX vector families for 16-byte, 32-byte, and reduced-width internal vector operations.
- `PARTIAL_INT_MODE (TI, 128, PTI)` introduces `PTImode`, a restricted 128-bit integer mode intended for GPR-only use and even/odd register-pair constraints.
- `OPAQUE_MODE (OO, 32)` and `OPAQUE_MODE (XO, 64)` provide mode shells for `__vector_pair` and `__vector_quad`.

## Control Flow
- There is no runtime control flow; the file participates in GCC's mode-generation phase when machine modes are compiled from `.def` inputs.
- The most important ordering logic is encoded structurally: KF, TF, and IF are intentionally declared in that order so machine-independent widening does not treat IBM extended double (`IFmode`) as a widening target when IEEE 128-bit hardware support exists.
- Vector-mode declarations are grouped by use case: standard VMX/VSX 16-byte vectors, paired 32-byte vectors for permute/select/concat-style operations, half-vector internal modes, then special-purpose partial/opaque modes.

## Dependencies
- The file depends on GCC's mode-definition framework recognizing macros such as `FLOAT_MODE`, `CC_MODE`, `VECTOR_MODES`, `VECTOR_MODE`, `PARTIAL_INT_MODE`, and `OPAQUE_MODE`.
- The formats `ieee_quad_format` and `ibm_extended_format` come from GCC's floating-format infrastructure rather than this file.
- Comments reference `rs6000_option_override_internal`, indicating that later RS/6000 option-processing code may retarget `TFmode` between IEEE and IBM semantics.

## Integration Points
- These mode declarations feed directly into generated mode tables used throughout GCC middle-end and RS/6000 backend code.
- The explicit 128-bit floating-mode ordering integrates with machine-independent widening logic by constraining which mode relationships the generic compiler sees.
- The condition-code modes integrate with compare and branch patterns in the RS/6000 machine description, letting the backend choose distinct RTL modes for unsigned, floating-point, and equality-only CR interpretations.
- Vector and opaque modes integrate with Altivec/VSX builtins, register allocation, pattern matching, and ABI-visible types such as `__vector_pair` and `__vector_quad`.
- `PTImode` integrates with atomic and register-allocation constraints by providing a TImode-like representation that can be forced into GPRs or even/odd pairs.

## Risks
- The critical risk in this file is semantic ordering rather than syntax. Reordering `KF`, `TF`, and `IF` would change how generic widening heuristics reason about 128-bit arithmetic and could reintroduce unwanted conversions through software helper calls.
- `TFmode` is intentionally ambiguous in the comments: it is defined here with `ieee_quad_format` but later adjusted by option override logic. That means downstream users cannot infer full semantics from this file alone.
- Vector and opaque modes are small declarations with wide backend impact. Removing or reshaping them can cascade into pattern mismatches, builtin ABI breaks, or invalid register-class assumptions elsewhere in the RS/6000 port.

## Test and Build Signals
- Because this file is declarative, failures usually surface during mode-table generation, machine-description compilation, or later code generation when expected modes are absent or differently ordered.
- Useful validation signals include compile tests for IEEE 128-bit versus IBM extended double arithmetic, vector builtin lowering, quad-atomic operations using `PTImode`, and compare/branch patterns that depend on `CCUNS`, `CCFP`, or `CCEQ`.
- The explanatory comments themselves identify a regression target: preventing machine-independent widening from converting IBM extended double operations into IEEE 128-bit operations on ISA 3.0 hardware.
