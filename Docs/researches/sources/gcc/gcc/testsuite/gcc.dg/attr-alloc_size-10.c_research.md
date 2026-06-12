# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_size-10.c

## Purpose
This compile-only regression test checks that GCC does not issue false `-Walloc-size-larger-than` diagnostics for many anti-range shapes. Its focus is the absence of warnings, not the presence of them.

## Important APIs/Data Structures
- `Macro `TEST(T, min, max)` that generates one attributed allocator call site per anti-range shape.`
- `A wide selection of signed, unsigned, and pointer-difference integer types.`
- ``alloc_size (1)` declarations created inside each generated helper.`

## Control Flow
The macro-generated functions adjust an input so it falls outside a nominated interval and then pass it to an `alloc_size(1)` allocator. The source enumerates many anti-range intervals across signed and unsigned types, relying on the fact that successful compilation without warnings is the intended outcome.

## Dependencies
Important harness options: `dg-options "-O2 -Walloc-size-larger-than=12" `, `dg-options "-Wno-overflow" { target { ! int32plus `.

## Integration Points
It stresses the middle end's anti-range representation and the consumer that turns those ranges into allocation-size warnings. The opening source comment frames the testcase as: Verify that -Walloc-size-greater-than doesn't cause false positives for anti-ranges.  Note that not all of the statements used to create anti-ranges below result in the argument being represented as an anti range.  { dg-do compile } { dg-options "-O2 -Walloc-size-larger-than=12" } { dg-options "-Wno-overflow" { target { ! int32plus } } }.

## Risks
Anti-range reasoning is subtle and heavily optimization-dependent. This file can start failing either because GCC becomes over-conservative and warns too much, or because value-range canonicalization changes shape.

## Test/Build Signals
The primary harness mode is `dg-do compile `.
