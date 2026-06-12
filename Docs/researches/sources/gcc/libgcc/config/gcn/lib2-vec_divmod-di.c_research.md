# Research: sources/gcc/libgcc/config/gcn/lib2-vec_divmod-di.c

## Purpose
Implements the 64-bit vector divide/modulo fallback for amdgcn using masked vector control flow and macro-generated wrapper variants for smaller vector widths.

## Important APIs/Data Structures
- A V64-lane unsigned helper computes packed quotient/remainder pairs per lane.
- A signed wrapper converts negative lanes to magnitudes and restores quotient/remainder signs afterward.
- `DEF_VARIANTS` and related macros synthesize the exported vector helper families.

## Control Flow
The unsigned helper mirrors scalar restoring division but under vector masks and conditional moves. The signed wrapper only handles sign normalization, conversion between signed/unsigned vector views, and unpacking/repacking of the pair result.

## Dependencies
Depends on `lib2-gcn.h` for vector typedefs and on `amdgcn_veclib.h` for masked loop and pack/unpack macros.

## Integration Points
This source is part of the target vector arithmetic fallback path used when hardware vector integer division is not emitted directly.

## Risks
The iterative algorithm is latency-heavy and highly sensitive to helper-macro semantics; a bad mask or packing change breaks every generated vector width.

## Test/Build Signals
Build signal is successful macro expansion and symbol generation for the expected vector widths. Runtime signal is lane-wise parity with scalar reference division.
