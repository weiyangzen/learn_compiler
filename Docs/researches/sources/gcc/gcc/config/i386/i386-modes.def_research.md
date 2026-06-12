# Research: sources/gcc/gcc/config/i386/i386-modes.def

## Purpose
This `.def` file declares the machine modes that the i386 backend adds or specializes beyond GCC’s generic mode set. It defines x86 floating-point formats, condition-code modes, vector modes, wide integer modes, and partial-integer helper modes that the backend relies on for RTL generation and recognition (lines 20-119).

## Important APIs/Data Structures
- Floating-point mode declarations:
  `FRACTIONAL_FLOAT_MODE (XF, ...)`, `FLOAT_MODE (TF/HF/BF, ...)`, and `ADJUST_FLOAT_FORMAT/BYTESIZE/ALIGNMENT` establish x86-specific long-double, half, bfloat16, and quad semantics.
- Condition-code modes:
  `CC_MODE (...)` entries define multiple x86-specific flag interpretations such as `CCNO`, `CCGOC`, `CCGZ`, `CCA`, `CCC`, `CCO`, `CCP`, `CCS`, `CCZ`, and `CCFP`.
- Vector modes:
  `VECTOR_MODES` and `VECTOR_MODE` instantiate the wide range of integer and floating vector modes used by SSE/AVX/AVX-512 code generation, including unusual helper modes like `V1TI`, `V2QI`, `V12QI`, `V14QI`, `V6HI`, and `V6HF`.
- Integer and partial-integer modes:
  `INT_MODE (OI, 32)` and `INT_MODE (XI, 64)` extend scalar integer width coverage, while `PARTIAL_INT_MODE` declarations such as `P2QI`, `P2HI`, and `POI` support register-pair or overflow-checking use cases.

## Control Flow
- There is no runtime control flow; this file is consumed by GCC’s mode-generation machinery.
- Inclusion under different macro definitions during build generates internal mode tables, enums, predicates, and helper metadata for the compiler.
- The `ADJUST_*` directives add target-dependent conditionality, especially for `XFmode`, whose size/alignment depend on target long-double configuration.

## Dependencies
- Depends on GCC’s mode-definition framework and the macros it provides when consuming `.def` files.
- References target configuration predicates and format descriptors such as `TARGET_128BIT_LONG_DOUBLE`, `TARGET_96_ROUND_53_LONG_DOUBLE`, `ieee_extended_intel_*_format`, `ieee_quad_format`, and `arm_bfloat_half_format`.
- Closely coupled to machine descriptions and target code that expect these named modes to exist.

## Integration Points
- Supplies the mode universe used by i386 RTL expanders and optimizers, including code in `i386-features.cc` that manipulates `V4SImode`, `V2DImode`, `V1TImode`, and related modes directly.
- Connects ABI decisions, especially around `XFmode`, to the backend’s type layout and calling convention behavior.
- The specialized CC modes integrate with instruction predicates, compare expansion, and condition-code interpretation throughout the x86 machine description.

## Risks
- Mode-definition changes are high impact: removing or altering a mode can invalidate existing RTL patterns, predicates, or optimizations across the backend.
- Conditional `XFmode` layout logic must remain synchronized with ABI expectations. A mismatch would affect data layout, calling conventions, and debug info.
- Some helper vector modes are intentionally nonstandard or odd-sized; careless cleanup could break legal-but-special RTL patterns used in lowering and optimization.

## Test/Build Signals
- Build failures typically arise in generated mode tables or in downstream machine-description code that references missing or changed modes.
- ABI tests around `long double`, `__float128`, and vector types are important signals for this file’s correctness.
- Optimizer and codegen regressions in SSE/AVX/AVX-512 and flag-handling tests are likely to reflect mode-definition issues originating here.
