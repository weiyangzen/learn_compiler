# Research: sources/gcc/gcc/gimple-streamer.h

## Purpose
This header is the public entry point for GIMPLE basic-block streaming. It declares the one reader and one writer routine that the rest of GCC uses to deserialize and serialize GIMPLE CFG blocks.

## Important APIs/data structures
- `input_bb(class lto_input_block *, enum LTO_tags, class data_in *, struct function *, int)`: reads one basic block, including statements and PHIs, from a stream.
- `output_bb(struct output_block *, basic_block, struct function *)`: writes one basic block to a stream.
- Includes `tree-streamer.h`, which provides the lower-level tree-streaming framework and supporting types used by both functions.

## Control flow
The header contains no executable logic. Its role is to define the narrow handoff between higher-level streaming/LTO code and the concrete implementations in `gimple-streamer-in.cc` and `gimple-streamer-out.cc`. Callers supply the stream container and function/CFG context; the callee performs the detailed record traversal.

## Dependencies
- Depends directly on `tree-streamer.h`.
- Assumes callers have visibility into GCC core types such as `lto_input_block`, `data_in`, `output_block`, `basic_block`, `function`, and `enum LTO_tags`.

## Integration points
- Serves as the shared contract between the reader and writer implementations and all upstream LTO/streaming orchestration code.
- The paired declarations make the file the obvious synchronization point when the streaming protocol evolves; both sides must remain semantically aligned with this interface.
- Because the API operates on basic blocks, it sits at the CFG boundary rather than whole-function orchestration, enabling higher-level code to manage function-level order and context.

## Risks
- The interface is intentionally minimal, which keeps coupling low but also means protocol expectations are implicit rather than encoded in types.
- Any caller that invokes `input_bb` or `output_bb` with mismatched function/CFG state can corrupt streaming results even though the header itself cannot express those invariants.
- Changes to lower-level streaming types in `tree-streamer.h` can ripple here quickly because this header re-exports that dependency.

## Test/build signals
- The header guard `GCC_GIMPLE_STREAMER_H` and the paired declarations are the clearest build-time signals that this is a subsystem boundary header.
- Successful compilation mainly checks that upstream code and the in/out implementations agree on the function signatures.
- Behavioral testing is indirect through round-trip streaming and LTO tests that call into these two entry points.
