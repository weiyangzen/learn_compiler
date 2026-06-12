# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-loop-doom-v_video.c

## Purpose
Reduced from a -Wanalyzer-infinite-loop false positive seen in Doom's v_video.c, which is under the GPLv2 or later. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `V_DrawBlock`
- Externally modeled APIs/calls: `__builtin_memcpy`

## Control flow
- `V_DrawBlock` (lines 10-31): contains loop-driven path exploration; uses `dg-bogus` checks to forbid false positives such as `infinite loop`.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior
- Preserves provenance from an upstream real-world code fragment, which makes it an integration guard for analyzer behavior on imported patterns

## Risks
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- Forbidden diagnostics: `infinite loop`
