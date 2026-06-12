# Research: sources/gcc/gcc/analyzer/inlining-iterator.h

## Purpose
Declares helper iterators that reconstruct source-level inlining chains from location blocks so analyzer diagnostics can report more user-meaningful function/depth information after front-end inlining.

## Important APIs/Data Structures
- `inlining_iterator`: walks abstract-origin blocks from innermost to outermost, exposing `get_fndecl`, `get_callsite`, and `get_block`.
- `prepare_iteration`: internal state machine that discovers the next function decl or outer context.
- `inlining_info`: summarizes the innermost function decl and extra stack frames implied by the inlining chain.

## Control Flow
- Construction seeds the iterator from `LOCATION_BLOCK(loc)` and immediately prepares the first iteration.
- `next` advances to `m_next_abstract_origin` and re-runs discovery.
- `inlining_info` consumes the iterator to count frames and compute `m_extra_frames`.

## Dependencies
- Uses GCC location/block/function tree APIs such as `LOCATION_BLOCK`, `BLOCK_ABSTRACT_ORIGIN`, `BLOCK_SUPERCONTEXT`, and `FUNCTION_DECL`.

## Integration Points
- Intended to adjust `checker_event` function/depth reporting.
- Comments explicitly compare behavior with other GCC diagnostic printers and JSON optimization-record output.

## Risks
- Logic depends on GCC debug/inlining metadata layout; unusual block shapes or missing abstract origins can degrade to coarse reporting.
- `m_outer_fndecl` is captured but not exposed here, so consumers only get inner decl and frame offset.

## Test/Build Signals
- Header-only utility likely exercised indirectly by analyzer diagnostic formatting tests.
- No explicit selftests in the file; correctness is tied to emitted event locations and stack-depth narration.
