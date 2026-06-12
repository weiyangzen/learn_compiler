# Research: sources/gcc/libdecnumber/decQuad.c

## Purpose
This file instantiates the full 128-bit decimal floating-point operational surface for `decQuad` by binding generic shared implementations to quad-specific constants and function names.

## Important APIs/Data Structures
The key content is the macro map: format constants like `DECPMAX`, `DECEMIN`, `DECBYTES`, and `DECLETS`; function aliases from generic `decFloat*` names to `decQuad*`; and inclusion of shared implementation bodies via `decCommon.c` and `decBasic.c`. Through those aliases, the file exposes conversions, arithmetic, comparisons, classification, and utility routines declared in `decQuad.h`.

## Control Flow
There is almost no direct C logic in this file. Control flow comes from the included shared implementation files, which see the quad-specific macro environment and emit quad-specialized functions. Including both `decCommon.c` and `decBasic.c` means `decQuad` gets non-arithmetic utilities and arithmetic/basic-format operations.

## Dependencies
It includes `decContext.h`, `decQuad.h`, and `decNumberLocal.h`, then textually includes `decCommon.c` and `decBasic.c`. The correctness of this file depends on the shared source templates honoring the macro contract.

## Integration Points
`decQuad` is the fixed-width 128-bit decimal API used above `decimal128` storage conversions. The header also maps `decQuadToNumber` and `decQuadFromNumber` to the DPD `decimal128` implementation, so this file fits into a two-layer stack: shared decimal-float behavior plus DPD interchange.

## Risks
This design is compact but fragile. Macro mismatches can silently generate wrong code or wrong symbol names, and textual inclusion of C sources makes build diagnostics harder to localize. Because the implementation is inherited from shared files, any change in those shared bodies affects quad behavior even though this wrapper stays unchanged.

## Test/Build Signals
Build-time specialization is explicit in the macro block and in the inclusion of both `decCommon.c` and `decBasic.c`. There are no direct local tests, so validation depends on exercising the generated `decQuad*` entry points and any debug paths enabled in shared code through `DECCHECK` or `DECTRACE`.
