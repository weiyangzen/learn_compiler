# Research: sources/gcc/gcc/testsuite/gcc.dg/Woverlength-strings-pedantic-c89.c

## Purpose
-Woverlength-strings complains about string constants which are too long for the C standard's "minimum maximum" limits.  It is off by default, but implied by -pedantic. This GCC C testsuite file targets the `Woverlength-strings-pedantic-c89.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The file is primarily declarative and shapes analysis context for compile-time diagnostics. Its behavior is gated by `{ dg-options "-std=c89 -pedantic" }`.

## Important APIs/Data Structures
- Key globals or file-scope declarations: `const char x510[] = HUN HUN HUN HUN HUN TEN;`; `const char x4096[] = THO THO THO THO TEN TEN TEN TEN TEN TEN TEN TEN TEN "123456";`.
- Preprocessor surface: `#define TEN "xxxxxxxxxx"`; `#define HUN TEN TEN TEN TEN TEN  TEN TEN TEN TEN TEN`; `#define THO HUN HUN HUN HUN HUN  HUN HUN HUN HUN HUN`.

## Control Flow
There is no runtime-oriented execution contract here; GCC's parser, folder, and warning passes are the real consumers of the file. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Compiler mode: `{ dg-options "-std=c89 -pedantic" }`.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Build flags: `{ dg-options "-std=c89 -pedantic" }`.
- In-source diagnostic annotations: 2 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
