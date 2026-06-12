# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/varargs-4.c

## Purpose
This is a comprehensive ABI/layout regression test for a struct containing scalar fields plus a `vector float`. It checks field offsets, padding behavior, structure assignment, returns by value, address passing, manual field copies, and variadic recovery of the same value pattern.

## Important APIs/data structures
- `typedef struct n_a { signed char m1; short m2; int m3; double m4; vector float m5; } n_a;`
- `lay(...)` scans a byte buffer at bit granularity to verify that writing one field only affects that field's storage region.
- Helpers include `initn_a`, `valuen_a`, `addrn_a`, `eqn_a`, `getsn_a`, `varlistn_a`, and `varargsn_a`.
- Global `gn_a` stores one persistent instance for return-by-value and by-address checks.

## Control flow
- `test()` first verifies structure assignment behavior using an array `v` and embedded struct `s`.
- It checks a static initializer `i`, then calls `initn_a(...)` to validate `sizeof`, `offsetof`, and field-isolation behavior through `lay(...)`.
- It runs the variadic path `varargsn_a(...)`, fills `gn_a`, retrieves it by value and by pointer, and checks both forms.
- It also copies fields manually from one array slot to another and validates the copied struct content.

## Dependencies
- Depends on `harness.h`, `<stdarg.h>`, `<stddef.h>`, and `<string.h>`.
- Uses `offsetof`, `memset`, vector comparisons, and variadic extraction with scalar promotion rules.

## Integration points
- Strong integration with PowerPC ABI rules for vector-containing aggregates.
- Bridges front-end layout, middle-end aggregate assignment, return-value ABI, and varargs support in one file.

## Risks
- Dense and multi-purpose: a failure may come from layout, varargs, copy semantics, or return conventions, so diagnosis can require narrowing.
- The bit-level `lay(...)` checker assumes the all-ones initialization pattern is preserved outside the written field.

## Test/build signals
- Runtime pass depends on many `check(...)` assertions covering offsets, sizes, field isolation, assignment, returns, pointer access, and varargs behavior.
