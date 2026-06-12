# Research: sources/gcc/gcc/testsuite/gcc.dg/Wpadded.c

## Purpose
Source: EMC. This GCC C testsuite file targets the `Wpadded.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The file is primarily declarative and shapes analysis context for compile-time diagnostics. Its behavior is gated by `{ dg-options "-Wpadded -fpack-struct=8" }`, `{ dg-additional-options "-mno-ms-bitfields" { target *-*-mingw* } }`.

## Important APIs/Data Structures
- Data structures: `struct foo { char bar; long baz; }`.
- Key globals or file-scope declarations: `futz;`.

## Control Flow
There is no runtime-oriented execution contract here; GCC's parser, folder, and warning passes are the real consumers of the file. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wpadded -fpack-struct=8" }`; `{ dg-additional-options "-mno-ms-bitfields" { target *-*-mingw* } }`.
- Target or expectation gating: `{ dg-additional-options "-mno-ms-bitfields" { target *-*-mingw* } }`; `long baz; /* { dg-warning "padding struct to align" "" { target { ! default_packed } } }`.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wpadded -fpack-struct=8" }`; `{ dg-additional-options "-mno-ms-bitfields" { target *-*-mingw* } }`.
- In-source diagnostic annotations: 1 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
