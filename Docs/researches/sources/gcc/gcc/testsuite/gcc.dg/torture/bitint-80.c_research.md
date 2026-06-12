# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-80.c

## Purpose
This file is a close variant of `bitint-79.c`, but the destination bit-fields are much narrower relative to the containing type: 235 bits inside 255-bit structs and 2027 bits inside 2047-bit structs. It checks truncation and preservation of neighbors under those tighter store widths.

## Important APIs/Data Structures
The helper set mirrors `bitint-79.c`: `foo255`, `bar255`, `baz255`, `qux255`, and the 2047-bit counterparts, each storing `x + y` into field `d`. The structs differ only in the width of `d`.

## Control Flow
`main` runs the same style of sequence as `bitint-79.c`: initialize structs, call helpers with unsigned and signed operands, and verify both the stored `d` value and all unaffected fields.

## Dependencies
The test depends on wide bit-field writeback, truncation to non-byte-aligned widths, and correct mixed signedness handling during assignment to unsigned fields.

## Integration Points
This broadens the bit-field-assignment coverage by testing more aggressive truncation widths, which is useful for code paths that optimize masks or storage chunks differently based on field size.

## Risks
Mask generation and writeback are riskier here because the field width is farther from the container width. An off-by-one mask or wrong chunk size can clobber adjacent data.

## Test/Build Signals
Success signal: all post-call struct comparisons succeed. Build signal: like `bitint-79.c`, the 255-bit and 2047-bit variants are independently guarded.
