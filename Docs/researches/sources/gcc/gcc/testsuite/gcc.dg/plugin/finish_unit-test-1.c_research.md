# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/finish_unit-test-1.c

## Purpose
- Provides a minimal translation unit to drive the `PLUGIN_FINISH_UNIT` callback in the finish-unit plugin.
- The source itself has no assertions because the interesting effect is callback-time graph mutation, not visible diagnostics.

## Important APIs/Data Structures
- The only program API is `main`, which simply returns zero.
- The important contract is compile-only execution under `-O`, ensuring the plugin sees a normal unit-finalization sequence.

## Control Flow
- Compilation finishes the translation unit and then the plugin callback runs, calling `cgraph_build_static_cdtor`.
- The harness passes by not crashing or rejecting the callback-time callgraph mutation.

## Dependencies
- Depends on `finish_unit_plugin.cc` and late callgraph support in GCC.
- No runtime execution is required.

## Integration Points
- Direct workload counterpart to `finish_unit_plugin.cc`.
- The absence of text expectations means the integration contract is build stability rather than message content.

## Risks
- Silent compile-only tests are strong crash detectors but weak semantic proofs.
- A wrong synthetic node that still lets compilation succeed would go unnoticed here.

## Test/Build Signals
- Compiled with `-O` and `dg-do compile`.
- Success is implicit: GCC must accept the file with the plugin loaded.
