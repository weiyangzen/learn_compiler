# Research: sources/gcc/gcc/config/s390/s390-modes.def

## Purpose

This file is the S/390 target's machine-mode inventory extension. It adds target-specific scalar, floating-point, condition-code, and vector modes on top of GCC's generic mode framework, and documents the semantics of the S/390 condition-code modes in detail so later RTL expansion and pattern selection can interpret them correctly.

## Important APIs/Data Structures

The file is a sequence of mode-definition macro invocations rather than C++ functions:

- `INT_MODE (OI, 32)` introduces a 256-bit integer mode used for `STACK_SAVEAREA_MODE`.
- `FLOAT_MODE (TF, 16, ieee_quad_format)`, `FLOAT_MODE (FPRX2, 16, ieee_quad_format)`, and `FLOAT_MODE (HF, 2, ieee_half_format)` define target-specific floating-point storage/representation modes.
- `CC_MODE(...)` definitions introduce many S/390-specific condition-code modes, including `CCZ`, `CCU`, `CCS`, `CCAP`, `CCAN`, `CCO`, `CCL1`, `CCL2`, `CCL3`, `CCSR`, `CCSFPS`, `CCT*`, `CCVI*`, `CCVF*`, `CCRAW`, and others.
- `VECTOR_MODES` and `VECTOR_MODE` define integer and floating-point vector shapes from single-element pseudo-vectors like `V1SI` up through larger zvector shapes like `V32QI`, `V16HI`, `V8SI`, `V4DI`, and floating modes such as `V16HF`, `V8SF`, and `V4DF`.

The long comment block is functionally important. It specifies the meaning of each condition-code mode, which instructions produce it, and how certain request-only modes map to the actual destination CC register modes.

## Control Flow

There is no runtime control flow. The effective control flow is inclusion order:

1. The GCC mode-generation machinery includes this file.
2. Each `*_MODE` macro invocation contributes one machine mode to the generated mode tables.
3. Later target code and machine descriptions rely on the generated mode names and semantics.

The comment block also describes semantic control flow external to this file, especially how request-only modes such as `CCA` and `CCT` are expected to be consumed and how `s390_select_cc_mode` or compare-style patterns should interpret them.

## Dependencies

- It depends on GCC's mode-definition framework, which supplies `INT_MODE`, `FLOAT_MODE`, `CC_MODE`, `VECTOR_MODES`, and `VECTOR_MODE`.
- The floating-point definitions depend on format descriptors such as `ieee_quad_format` and `ieee_half_format`.
- The condition-code comments explicitly depend on surrounding target logic such as `s390_select_cc_mode`, `s390_expand_addcc`, and machine-description patterns that use these modes.
- The vector mode set assumes the target backend and builtin logic understand the resulting mode names.

## Integration Points

- Generated mode enums and descriptors feed RTL pattern matching, instruction predicates, register allocation, and builtin lowering.
- The named condition-code modes are a contract with compare, branch, and vector-compare expansion code elsewhere in the S/390 backend.
- The vector modes integrate with both machine descriptions and frontend builtin logic that expects concrete vector type shapes.
- `FPRX2` and the condition-code modes are especially target-specific integration points because they encode storage and CC semantics that generic GCC modes do not provide.

## Risks

- The semantics of the CC modes live partly in comments and partly in code elsewhere. If the comments and the actual selectors drift apart, the mode names remain valid while behavior becomes wrong.
- Request-only modes such as `CCA` and `CCT` are subtle: they are never returned by `s390_select_cc_mode` but are still legal in matching contexts. That is easy to misuse.
- Reordering or removing mode definitions could affect generated mode numbering or downstream assumptions in machine descriptions.
- Vector mode coverage must stay aligned with zvector support in both backend patterns and frontend builtin exposure.
- Special storage distinctions such as `TF` versus `FPRX2` matter for ABI and instruction selection; conflating them would cause hard-to-debug backend errors.

## Test/Build Signals

- Mode-generation failures or missing macro definitions would surface at build time because this file is consumed directly by GCC's mode machinery.
- Condition-code regressions are most likely to appear in compare/branch codegen tests, overflow-checking tests, and vector-compare tests rather than as syntax failures.
- Vector builtin and autovectorization tests are indirect signals because they depend on the declared vector modes existing and matching the backend's expectations.
- ABI-sensitive floating-point tests, especially around 128-bit and half-precision handling, are relevant because this file defines the core target modes for those representations.
