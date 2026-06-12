# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstrict-aliasing-bogus-ref-all-2.c

## Purpose
This GCC C testsuite file targets the `Wstrict-aliasing-bogus-ref-all-2.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-bogus`, `dg-prune-output`, not with runtime checks. The translation unit exposes 2 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall" }`, `{ dg-options "-O2 -Wall -mabi=altivec" { target { { powerpc*-*-linux* } && ilp32 } } }`.

## Important APIs/Data Structures
- Functions: `extern __inline __m128i __attribute__((__gnu_inline__, __always_inline__, __artificial__)) _mm_load_si128 (__m128i const *__P)`; `__m128i get_vec(void)`.
- External declarations: `static const short __attribute__((__aligned__(16))) tbl[8] = { 1, 2, 3, 4, 5, 6, 7, 8};`.
- Typedefs: `typedef long long __m128i __attribute__ ((__vector_size__ (16), __may_alias__));`.
- GCC attributes are part of the test surface and influence inlining, nonnull contracts, or warning suppression paths where present.

## Control Flow
Top-level control flow is carried by `_mm_load_si128`, `get_vec`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall" }`; `{ dg-options "-O2 -Wall -mabi=altivec" { target { { powerpc*-*-linux* } && ilp32 } } }`; `{ dg-options "-O2 -Wall -msse2" { target { i?86-*-* x86_64-*-* } } }`.
- Target or expectation gating: `{ dg-options "-O2 -Wall -mabi=altivec" { target { { powerpc*-*-linux* } && ilp32 } } }`; `{ dg-options "-O2 -Wall -msse2" { target { i?86-*-* x86_64-*-* } } }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `ret = _mm_load_si128((__m128i *)tbl); /* { dg-bogus "type-punning" }`; `{ dg-prune-output ".*GCC vector returned by reference.*" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall" }`; `{ dg-options "-O2 -Wall -mabi=altivec" { target { { powerpc*-*-linux* } && ilp32 } } }`; `{ dg-options "-O2 -Wall -msse2" { target { i?86-*-* x86_64-*-* } } }`.
- In-source diagnostic annotations: 2 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
