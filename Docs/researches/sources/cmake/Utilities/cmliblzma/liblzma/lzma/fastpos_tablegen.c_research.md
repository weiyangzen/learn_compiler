# Research: sources/cmake/Utilities/cmliblzma/liblzma/lzma/fastpos_tablegen.c

## Purpose
Generates the source file containing `lzma_fastpos[]`, the lookup table used by the table-driven distance-slot logic.

## Important APIs/Data Structures
- `main()`: standalone generator entry point.
- Local `fastpos[1 << FASTPOS_BITS]` array: computed table before printing C source.

## Control Flow
The generator seeds the first two entries, fills the remaining entries by expanding each fast slot over its correct run length, and then prints a full C source file containing SPDX text, includes, and the initialized table.

## Dependencies
Includes standard `stdio.h` and `inttypes.h`, then `fastpos.h` with hidden-visibility macros neutralized so the generator can reuse the same constants.

## Integration Points
This file is part of the build-generation toolchain rather than the runtime library. Its output becomes `fastpos_table.c`.

## Risks
Any generator/runtime mismatch would silently poison every table-based distance-slot calculation. Because it emits source text, formatting or include drift can also break generated-file reproducibility.

## Test/Build Signals
Regenerating `fastpos_table.c` and diffing it against the checked-in/generated version is the core signal. The generator is also a useful oracle for testing `fastpos.h` logic.
