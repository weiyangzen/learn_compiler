# Research: sources/cmake/Utilities/cmbzip2/randtable.c

## Purpose
This file provides the fixed pseudo-random sequence used to decode and support the legacy bzip2 block-randomization feature.

## Important APIs/Data Structures
Its only exported symbol is `Int32 BZ2_rNums[512]`. The table is consumed through the `BZ_RAND_INIT_MASK`, `BZ_RAND_MASK`, and `BZ_RAND_UPD_MASK` macros declared in `bzlib_private.h`.

## Control Flow
There is no executable logic here. The file is a static data source used by decompression code to step through a 512-entry cycle and flip bits when processing older randomised blocks.

## Dependencies
The file includes `bzlib_private.h` for type declarations and the external-symbol contract.

## Integration Points
`bzlib.c` and `decompress.c` use the randomization macros that indirectly index into this table. `compress.c` always writes the randomization flag as false for new blocks, but the decoder still depends on this table for backward compatibility.

## Risks
Like `crctable.c`, the main risk is accidental data corruption. Since modern encoders no longer emit randomised blocks, regressions here may remain dormant unless older archives are exercised.

## Test/Build Signals
The comment explicitly frames the table as legacy support. Its continued presence is a compatibility signal rather than a modern-code-path performance feature.
