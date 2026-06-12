# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/dyn_groupprivate-2.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite tracks the nascent `dyn_groupprivate` clause, including current unimplemented status and parser diagnostics. It uses `dyn_groupprivate-2.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `target`. Local helper/API symbols: `f`.

## Control Flow
Each statement is a small target region whose only job is to carry a `dyn_groupprivate` clause. The file therefore acts as a parser and feature-status harness, with diagnostics or original-tree scans standing in for runtime behavior.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed. Files expecting `sorry, unimplemented` messages depend on current front-end feature-gating rather than runtime support.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. Offload-facing files also exercise the same metadata paths used by target, teams, and mapping constructs elsewhere in GCC.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct. These files intentionally sit near unimplemented features, so behavior may flip from message-only to full semantic checking as support lands.

## Test/Build Signals
`dg-do` directives request `compile`. The file encodes 17 expected `dg-error` diagnostics. It also tracks 3 expected warnings. Feature-status expectations add 6 `dg-message` checks.
