# Research: sources/gcc/libdecnumber/decNumberLocal.h

## Purpose
This is the internal configuration and macro layer for `libdecnumber`. It centralizes type aliases, endian handling, lookup-table declarations, storage/load helpers, fixed-width decimal helpers, and a large amount of performance-critical bit-manipulation logic.

## Important APIs/Data Structures
Important definitions include local scalar aliases (`Int`, `uInt`, `Unit`, `Long`), tuning flags (`DECUSE64`, `DECCHECK`, `DECALLOC`, `DECTRACE`, `DECBUFFER`), arithmetic helpers (`LONGMUL32HI`, `X10`, `ROUNDUP`), and decNumber limits (`DECNUMMAXP`, `DECNUMMAXE`, `DECNUMMINE`). The `bcdnum` struct is the key format-neutral fixed-width helper, carrying BCD coefficient endpoints, sign, and exponent/special-tag state. The header also declares shared DPD tables and fixed-width decode macros such as `GETCOEFF`, `GETCOEFFBILL`, and `GETCOEFFTHOU`.

## Control Flow
There are no normal functions here; control is expressed through conditional compilation and macro expansion. The file first establishes platform and type policy, then arbitrary-precision helpers, then fixed-width decimal helpers gated by format-specific macros like `DECPMAX`. Many downstream C files include this header only after defining those format-selection macros so the right decoding and predicate macros are instantiated.

## Dependencies
It includes `<stdlib.h>`, `<string.h>`, `dconfig.h`, `decDPDSymbols.h`, and later `decCommonSymbols.h`. It assumes `decNumber.h` or a fixed-width header was included first so types like `decNumberUnit`, `decNumber`, and `DECFLOAT_*` constants already exist.

## Integration Points
Every listed implementation module depends on this file for endian-safe byte/word access, DPD table declarations, and shared predicates. `decPacked.c` uses generic decimal helpers like `DECPOWERS`; `decSingle.c` and `decQuad.c` rely on the format-specialized macro families; `decimal32/64/128.c` rely on the byte/word storage helpers and DPD lookup declarations.

## Risks
This header is dense and macro-heavy, so misuse can cause silent logic or aliasing bugs. Many macros require scratch locals with exact names like `uiwork` or `uswork`; using them in the same expression level can fail. The file is also extremely configuration-sensitive: endianness, `DECDPUN`, and `DECPMAX` alter storage logic and even which helper macros exist.

## Test/Build Signals
The file contains several compile-time checks, including `#error` on digit/exponent limit mismatches and unsupported `DECDPUN` values. Debug/test instrumentation is explicitly surfaced through `DECCHECK`, `DECTRACE`, and conditional declarations like `decShowNum`.
