# Research: sources/gcc/gcc/loop-unroll.h

## Purpose
This header is the minimal public interface for GCC’s RTL loop-unrolling implementation. It exposes the top-level loop unrolling driver and a CFG helper used to split an edge and inject RTL on it.

## Important APIs/Data Structures
- `extern void unroll_loops (int);`
  - Entry point for the RTL loop-unrolling pass implementation in `loop-unroll.cc`.
  - The `int` argument is a flags word controlling which unroll strategies are enabled.
- `extern basic_block split_edge_and_insert (edge, rtx_insn *);`
  - Helper that splits a CFG edge, inserts a sequence of RTL instructions into the created block, and returns that block.
- Exposed GCC types used by the declarations:
  - `basic_block`
  - `edge`
  - `rtx_insn`

## Control Flow
1. Pass scheduling or another RTL loop component includes this header.
2. It invokes `unroll_loops(flags)` to let `loop-unroll.cc` inspect loops, choose a strategy, and rewrite eligible loops.
3. During runtime-trip-count unrolling and related CFG preparation, callers may use `split_edge_and_insert` to materialize initialization or branch sequences on a control-flow edge.

## Dependencies
- This header assumes the including translation unit already has GCC core RTL/CFG types in scope, since it does not include any other header directly.
- Its declarations are implemented in `sources/gcc/gcc/loop-unroll.cc`.

## Integration Points
- Serves as the interface boundary between the unroller implementation and the rest of the RTL pass pipeline.
- The `split_edge_and_insert` declaration makes a helper from the unroller available to any other RTL code that already works in terms of `edge`, `basic_block`, and `rtx_insn`.

## Risks
- The header intentionally carries almost no context. That keeps it lightweight, but it also means type availability and call-contract understanding are pushed onto includers.
- `split_edge_and_insert` looks generic, but its implementation comments in `loop-unroll.cc` note assumptions about inserted instruction sequences not containing practical control flow. Callers that violate those assumptions risk CFG inconsistencies.
- Because only raw `int` flags are declared for `unroll_loops`, misuse is easy unless callers already know the expected bitmask conventions from the implementation and surrounding pass infrastructure.

## Test/Build Signals
- Build integration signal is straightforward: if the function signatures drift from `loop-unroll.cc`, C++ compilation and linkage will fail.
- Runtime confidence comes indirectly from the loop-unroll pass tests and any callers that rely on `split_edge_and_insert` in exercised CFG-transform paths.
