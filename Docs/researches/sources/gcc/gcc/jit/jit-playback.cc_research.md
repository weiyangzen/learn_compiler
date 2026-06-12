# Research: sources/gcc/gcc/jit/jit-playback.cc

## Purpose
`jit-playback.cc` is the execution core of libgccjit. It turns recorded API actions into GCC `tree` nodes, finalizes functions and globals through the GCC middle-end, manages source locations and diagnostics, drives the embedded or external GCC driver, and optionally loads the resulting shared object back into memory.

## Important APIs/Data Structures
- `playback::context` is the central replay engine. It owns the recording context pointer, temporary directory, function/global vectors, source-location caches, and target information.
- Wrapper hierarchy:
  - `type`, `compound_type`, `field`, `function`, `block`, `rvalue`, `lvalue`, `param`, `source_file`, `source_line`, `location`.
- Global coordination state:
  - `static std::mutex jit_mutex`
  - `playback::context *active_playback_ctxt`
- Compilation subclasses:
  - `compile_to_memory`
  - `compile_to_file`
  - `populate_target_info`
- Important helper flows:
  - `replay()`
  - `compile()`
  - `handle_locations()`
  - `invoke_driver()`
  - `dlopen_built_dso()`

## Control Flow
Replay starts in `playback::context::replay()`. It initializes primitive type names, calls `jit_target_init()`, pre-creates optimization-sensitive builtins, asks the recording context to replay into this playback context, clears recording-to-playback associations, clears builtin attribute caches, processes deferred locations, finalizes globals, assembles block-local statements into per-function statement lists, and finally postprocesses each function through gimplification and cgraph finalization.

The node-construction surface is broad: `new_type`, `new_field`, `new_compound_type`, `new_function`, `new_global`, `new_ctor`, unary/binary/comparison builders, casts, bitcasts, calls, array/vector accesses, and extended asm all create GCC tree nodes wrapped in playback objects. Many paths fold constant variables early using `fold_const_var` so globals and expressions are acceptable to later GCC passes. `function::postprocess()` is the point where generated trees become full GCC functions via `gimplify_function_tree()` and `cgraph_node::finalize_function()`.

Compilation happens separately in `compile()`. It creates a tempdir, builds fake compiler arguments from JIT options, acquires the global JIT mutex using `scoped_lock`, runs `toplev::main`, extracts requested dump files before `toplev::finalize()`, optionally dumps generated assembly, and delegates to subclass-specific `postprocess()`. `compile_to_memory::postprocess()` assembles/links the temp `.s` into a DSO and `dlopen`s it. `compile_to_file::postprocess()` either copies the `.s` directly or invokes the driver for object/shared/executable output.

Location handling is deferred because GCC linemap APIs require sorted file/line/column order. `new_location()` interns file/line/column wrappers; `set_tree_location()` only caches `(tree, location)` pairs; `handle_locations()` sorts files, lines, and columns, materializes linemap entries, and then writes the final `location_t` values back onto each cached tree node.

## Dependencies
- GCC middle-end infrastructure: trees, gimplifier, cgraph, dump manager, diagnostics, statements, folding, driver invocation, timevars, linemaps, and target hooks.
- JIT internals: [`jit-playback.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-playback.h), [`jit-result.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-result.h), [`jit-builtins.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-builtins.h), [`jit-tempdir.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-tempdir.h), [`jit-target.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-target.h).
- Frontend bridge globals from [`dummy-frontend.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/dummy-frontend.cc), notably `target_builtins` and `active_playback_ctxt`.
- Platform-specific dynamic loading: `dlopen` or Windows loader APIs.

## Integration Points
- [`dummy-frontend.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/dummy-frontend.cc) calls `replay()` from the fake parser hook and marks playback objects during GC.
- [`jit-builtins.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-builtins.cc) supplies builtin functions, builtin classes, and builtin attribute trees consumed in `new_function()` and `replay()`.
- [`jit-logging.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-logging.h) is used pervasively for tracing replay, compile, driver, and diagnostic steps.
- The public libgccjit API is effectively implemented through the recording-to-playback mappings realized here.

## Risks
- The file depends on a process-wide singleton replay model guarded by `jit_mutex`; any attempt to make GCC JIT compilation truly parallel would require major restructuring.
- Several lookups are linear scans (`get_source_file`, `get_source_line`, `get_location`) and are noted as optimization candidates.
- Some conversions and type operations are intentionally partial. Unsupported casts, target builtin signatures, or bitcasts can emit errors or abort depending on context settings.
- `new_global_initialized()` assumes initializer element sizes fall into 1/2/4/8-byte buckets.
- The compile pipeline mixes GCC global state, temp files, dump extraction, and dynamic loading; cleanup correctness depends on the `tempdir`/`result` ownership handoff.

## Test/Build Signals
- Build-time signal: this file is the densest integration point with GCC internals and will fail quickly if upstream tree/gimplify/driver interfaces change.
- Functional signal: successful JIT execution requires both `replay()` and `compile()` to succeed; either path can report errors back into the recording context.
- Debug signal: `GCC_JIT_BOOL_OPTION_DUMP_*`, requested dumps, and `JIT:` log output all originate from paths implemented here.
- Output signal: compile-to-memory depends on successfully producing and loading a DSO, while compile-to-file depends on correct driver invocation and file-copy semantics.
