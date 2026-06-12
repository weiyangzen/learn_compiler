# Research: sources/gcc/libgcc/config/libbid/bid_b2d.h

## Purpose

This header materializes the precomputed lookup tables that libbid uses to translate between 3-digit decimal groups and the 10-bit DPD/BID chunk representation used inside IEEE 754 decimal encodings. Its role is performance-oriented: callers can encode or decode grouped decimal digits by table lookup instead of recomputing DPD transforms at runtime.

## Important APIs/Data Structures

- `const UINT64 d2b[]`: primary decode table from a 10-bit BID/DPD chunk index to the corresponding integer value in the range `0..999`.
- `const UINT64 d2b2[]`, `d2b3[]`, `d2b4[]`, `d2b5[]`, `d2b6[]`: scaled decode variants that return the same decoded 3-digit value multiplied by `10^3`, `10^6`, `10^9`, `10^12`, and `10^15` respectively. These let callers accumulate multiple 3-digit chunks into larger coefficients without an extra multiply step.
- `const UINT64 b2d[]`: primary encode table from an integer triplet value `0..999` to its packed 10-bit DPD/BID code.
- `const UINT64 b2d2[]`, `b2d3[]`, `b2d4[]`, `b2d5[]`: encode variants that left-shift the packed 10-bit code by `10`, `20`, `30`, and `40` bits so multiple encoded triplets can be ORed directly into a wider BID coefficient field.
- All tables are flat `UINT64` arrays with literal initializers. There are no helper macros, structs, or functions in this file.

## Control Flow

There is no executable control flow in this header. The operational flow is implicit in how consumers are expected to use the data:

- For decoding, a caller indexes one of the `d2b*` tables with a 10-bit chunk extracted from a BID significand.
- The chosen table either returns the raw 3-digit value or a pre-scaled contribution for a specific decimal position.
- For encoding, a caller indexes `b2d` with a value `0..999` or indexes a shifted variant when assembling a multi-chunk BID payload.
- The caller combines several `b2d*` results with bitwise OR to form the packed coefficient representation.

The array contents also show that the decode side covers the full 10-bit code space rather than only the 1000 canonical triplets. Repeated decoded values indicate that reserved or redundant DPD patterns are intentionally collapsed onto equivalent numeric outputs.

## Dependencies

- The file assumes `UINT64` is already defined before inclusion; it does not include `bid_internal.h` or any other type header itself.
- It depends on consumers understanding the libbid convention that decimal coefficients are processed as 3-digit groups and that each group occupies a 10-bit DPD slot.
- Because the tables are definitions, not `extern` declarations, the build system must ensure this header is included only in controlled translation units.

## Integration Points

- This header is part of GCC's `libgcc/config/libbid` decimal runtime and supports fast coefficient packing/unpacking for BID-formatted decimal values.
- The `d2b*` family integrates with parsing, normalization, or coefficient expansion code that needs to convert packed 10-bit chunks back into base-10 groups.
- The `b2d*` family integrates with formatting or encoding paths that start from decimal triplets and need to assemble a BID significand efficiently.
- The shifted encode/decode variants indicate direct use in routines that process up to five or six 3-digit groups inside one wider intermediate coefficient.

## Risks

- This is a large hand-materialized dataset. A single incorrect literal can silently corrupt decimal conversion for a narrow subset of values.
- The file is a header without include guards and without `static`, so accidental inclusion from multiple translation units can create duplicate-definition linker failures.
- The file has no local type or range checks. If a caller indexes `b2d*` outside `0..999` or feeds a malformed chunk outside the intended `0..1023` range, behavior depends entirely on external bounds discipline.
- Duplicate decode outputs for non-canonical bit patterns are intentional but subtle. A maintainer unfamiliar with DPD could “simplify” them incorrectly and break compatibility with existing decode assumptions.

## Test/Build Signals

- The strongest build signal is successful compilation in a translation unit where `UINT64` is already defined and the table symbols are emitted exactly once.
- The strongest functional signal is round-trip coverage: encode `0..999` through `b2d`, decode the resulting code through `d2b`, and verify the original value is recovered.
- Additional regression value comes from multi-chunk assembly tests that combine `b2d` with `b2d2..b2d5` and compare the resulting packed fields against decode via `d2b` through `d2b6`.
- Because there is no executable code here, failures will usually surface indirectly as decimal conversion mismatches, malformed BID payloads, or duplicate-symbol link errors rather than as local unit-test assertions.
