# Research: sources/gcc/gcc/jit/jit-common.h

## Purpose
`jit-common.h` is the shared umbrella header for libgccjit internals. It documents the recording-versus-playback architecture, provides common declarations used across the JIT subsystem, defines small utility APIs like `jit_tree_chain_next`, and centralizes internal enums that are not directly exposed through the public C API.

## Important APIs/Data Structures
- The large file comment is architectural documentation: recording objects persist across API calls, while playback objects are temporary wrappers around GCC `tree` nodes created only during compilation.
- `jit_tree_chain_next(tree)` abstracts tree-chain walking by using `TYPE_NEXT_VARIANT` for type nodes and `TREE_CHAIN` for ordinary nodes.
- Forward declarations cover core JIT classes:
  - top-level: `result`, `dump`, `logger`, `builtins_manager`, `tempdir`
  - recording namespace: context, mementos, expressions, statements, blocks, fields, types, functions
  - playback namespace: context, wrappers, types, functions, blocks, values, locations
- `typedef playback::context replayer` names the active playback engine.
- `class dump` encapsulates writing JIT dumps to a file and optionally synthesizing recording locations while output is produced.
- `enum inner_bool_option` defines internal-only boolean switches such as `ALLOW_UNREACHABLE_BLOCKS`, `USE_EXTERNAL_DRIVER`, and `PRINT_ERRORS_TO_STDERR`.
- `enum global_var_flags` carries deferred-initialization hints for global playback.

## Control Flow
This file does not implement compilation logic directly, but it codifies how state moves through the system. Client API calls create recording objects. When compilation starts, a recording context builds a playback context, temporarily associates recording nodes with playback wrappers via `m_playback_obj`, and replays recorded actions into GCC. After replay, those associations must be cleared before garbage collection can occur. The `dump` class is a secondary utility path that emits textual dumps while optionally updating source locations as lines/columns advance.

## Dependencies
- Public libgccjit API via `libgccjit.h`.
- GCC data structures and helpers via `vec.h`, `tree.h`, `inchash.h`, and `tree-iterator.h`.
- GCC version-sensitive `GNU_PRINTF` macro support.

## Integration Points
- Every other file in this JIT subset includes or depends on this header, either directly or via other JIT headers.
- [`jit-logging.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-logging.h) uses `GNU_PRINTF` and shared declarations from here.
- [`jit-builtins.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-builtins.h) and [`jit-playback.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-playback.h) rely on the namespace skeleton and forward declarations defined here.

## Risks
- The architecture depends on strict lifetime discipline between recording and GC-managed playback objects; violating the “clear associations before GC” rule would create dangling pointers.
- `global_var_flags` and `inner_bool_option` are internal contracts enforced only by callers, so enum expansion can introduce subtle behavior drift if not updated across the stack.
- `jit_tree_chain_next` intentionally special-cases types; code that assumes ordinary `TREE_CHAIN` semantics for all nodes would mis-handle type graphs.

## Test/Build Signals
- Build-time signal: this header must remain compatible with both GCC core headers and the public `libgccjit.h` ABI surface.
- Documentation signal: the embedded architecture comment is effectively part of the subsystem contract and should stay aligned with actual replay behavior in implementation files.
- Utility signal: consumers that iterate type chains or use `dump` depend on the semantics declared here rather than local reimplementations.
