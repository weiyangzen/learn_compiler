# Research: sources/gcc/gcc/config/loongarch/loongarch-modes.def

## Purpose
This mode definition file declares the extra machine modes required by the LoongArch port, especially vector modes for LSX and LASX, the TF floating mode, the FCC condition-code mode, and holder modes used for data movement.

## Important APIs/data structures
- `FLOAT_MODE(TF, 16, ieee_quad_format)`: quad-precision floating-point mode.
- `CC_MODE(FCC)`: condition-code mode for floating-point FCC registers.
- Vector mode declarations for:
  - small integer/floating vectors
  - 128-bit LSX vectors
  - 256-bit LASX vectors
  - larger concat/data-movement vectors such as `V64QI`, `V32HI`, `V16SI`, `V8DI`, `V4TI`, `V16SF`, and `V8DF`
- Fractional/accumulator vector modes.
- `INT_MODE(OI, 32)`: 32-byte integer holder mode.

## Control flow
There is no runtime control flow. GCC’s mode-generation machinery includes this file to emit the target-specific `machine_mode` inventory and associated metadata.

## Dependencies
- Consumed by GCC’s mode generator and backend build pipeline.
- Supports builtin type construction in `loongarch-builtins.cc`, which names many of these modes directly.
- Supports vector code generation for LSX/LASX machine descriptions.

## Integration points
- Defines the vector mode universe used by LoongArch builtins, RTL patterns, and vector lowering.
- The holder/commented concat modes explain why some larger modes exist only for data movement, which informs how backend code should treat them.
- The TF and FCC definitions support frontend/backend floating-point features beyond vector code.

## Risks
- Mode additions or removals ripple widely into machine descriptions, builtin signatures, and vector lowering code.
- Some large modes are explicitly “only holders for vectors during data movement”; using them as computational modes elsewhere would be a design bug.
- Builtin and pattern code that assumes a specific mode width must stay synchronized with these declarations.

## Test/build signals
- Mode-generation success is the first build signal; broken mode declarations usually fail during generated header/source creation or backend compilation.
- Vector builtin tests, SIMD codegen tests, and floating-point condition-code tests indirectly verify that the declared modes are available and interpreted correctly.
