# Research: sources/cmake/Utilities/cmbzip2/spewG.c

## Purpose
This is a standalone data generator for large-file testing. It emits several gigabytes of repetitive but slightly varied text so bzip2 can compress it quickly while still exercising large-file handling.

## Important APIs/Data Structures
There are no reusable APIs beyond `main()`. The notable data structure is the global `buf[N_BUF]`, used with `setbuffer()` to enlarge stdout buffering.

## Control Flow
`main()` seeds `random()` deterministically with `srandom(1)`, installs a 1 MB stdio buffer, and loops through a fixed number of iterations derived from `MEGABYTES`. For each outer iteration it chooses a repeat count `p` between 25 and 74, then prints runs of `a`, `b`, and `c` strings with counts `p`, `p-1`, and `p+1` respectively before flushing stdout at the end.

## Dependencies
The file uses `_FILE_OFFSET_BITS 64` plus `<stdio.h>` and `<stdlib.h>`.

## Integration Points
This utility is external to the library. It exists to feed command-line `bzip2` testing, especially around files larger than 2 GB.

## Risks
The generator emits a very large amount of output and is intentionally time-consuming in I/O terms. Because the sequence is deterministic and synthetic, it is useful for stress testing but not representative of general data distributions.

## Test/Build Signals
The comments explicitly mention large-file support and even recommend an undocumented `--exponential` option for speed during testing. `_FILE_OFFSET_BITS 64` is a direct build signal that the target scenario is 64-bit file offset handling.
