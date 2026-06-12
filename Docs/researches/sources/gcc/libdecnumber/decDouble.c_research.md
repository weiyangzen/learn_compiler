# Research: sources/gcc/libdecnumber/decDouble.c

## Purpose
`decDouble.c` is the format-specialization unit for 64-bit decimal floating-point operations in libdecnumber. Rather than implementing each operation directly, it binds the generic shared decimal-float implementation files to the decimal64 parameter set and public `decDouble*` API names.

## Important APIs/Data Structures
The file itself defines no standalone functions textually; instead it establishes the entire `decDouble` operational surface by macro-mapping generic `decFloat*` identifiers to `decDouble*` names and then including shared implementation bodies from `decCommon.c` and `decBasic.c`. The key compile-time constants are the decimal64 format parameters: precision, exponent bounds, bias, byte size, declet count, string size, and next-wider format metadata.

The central data type comes from `decDouble.h`: the `decDouble` union. This source specializes generic logic for APIs such as `decDoubleFromString`, `decDoubleToString`, `decDoubleAdd`, `decDoubleMultiply`, `decDoubleQuantize`, comparisons, copies, classification helpers, and integer conversions.

## Control Flow
The main flow is template-style compile-time assembly:

- The file includes `decContext.h` and `decDouble.h` for public type and API contracts.
- It defines `DECPMAX`, `DECEMIN`, `DECEMAX`, `DECBIAS`, and other format constants so shared code sees the decimal64 configuration.
- It maps generic type names such as `decFloat` and `decFloatWider` to `decDouble` and `decQuad`.
- It maps every generic conversion, arithmetic, comparison, copy, and classification hook to the concrete `decDouble*` function name.
- It includes `decNumberLocal.h`, then textually includes `decCommon.c` and `decBasic.c`, which generate the real function bodies under the configured macro environment.

So runtime control flow lives mostly in the included shared sources, while this file controls which format parameters and symbol names those shared algorithms compile against.

## Dependencies
Direct dependencies are `decContext.h`, `decDouble.h`, `decNumberLocal.h`, `decCommon.c`, and `decBasic.c`. It also depends indirectly on `decQuad` as the next wider format for widening and conversion operations. The generic implementation files rely on the macro contract established here, so this source is tightly coupled to their expected preprocessor interface.

## Integration Points
This file is the integration seam between generic decimal-float algorithms and the decimal64 ABI. Any caller using the `decDouble*` API reaches implementations instantiated here. The widening macros connect decimal64 behavior to decimal128/`decQuad`, and the shared-code include model keeps behavior aligned with sibling specializations for other fixed-width decimal types.

## Risks
This design is concise but brittle: a missing or incorrect macro mapping can silently generate wrong code or wrong symbol names across a large API surface. Because function bodies come from included `.c` files, debugging can be less direct than ordinary compilation units. The heavy reliance on compile-time constants also means parameter drift between this file and `decDouble.h` would be dangerous. Any change to the shared implementation contract in `decCommon.c` or `decBasic.c` can break this unit without local edits.

## Test/Build Signals
The line count is small relative to the exported API because the real implementation is shared-code instantiation; that is a strong build-structure signal. Correct compilation depends on the macro set being complete before `decCommon.c` and `decBasic.c` are included. There are no tests in this file, so validation is implied through decimal64 arithmetic, conversion, and classification tests that exercise the generated `decDouble*` functions.
