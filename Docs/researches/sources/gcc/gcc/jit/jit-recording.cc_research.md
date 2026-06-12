# Research: sources/gcc/gcc/jit/jit-recording.cc

## Purpose

This file implements the libgccjit "recording" layer: it captures API calls as durable `recording::*` objects, validates the resulting graph, replays it into the lower-level `playback` layer for actual compilation, and emits human/debug artifacts such as C-like dumps, Graphviz dumps, and standalone reproducer source. In practice, `recording::context` is the central transaction object for building JIT IR incrementally before handing it to `jit-playback`.

## Important APIs/Data Structures

- `recording::context`
  Owns all recorded objects in `m_mementos` and tracks specialized collections such as `m_compound_types`, `m_globals`, `m_functions`, `m_top_level_asms`, requested dumps, command-line options, and diagnostics state. It also models parent/child context ancestry and caches basic types in `m_basic_types`.
- `recording::memento`
  Base abstraction for recorded operations and values. Concrete subclasses represent types, functions, blocks, statements, rvalues, lvalues, globals, locations, string literals, constructors, casts, calls, vector ops, and more. Each memento supports replay and usually dump/reproducer rendering.
- `recording::function`, `recording::block`, `recording::statement`
  These form the structured body representation for generated code. Functions own params, locals, and blocks; blocks own ordered statements and termination state; statements encode CFG edges for validation and dot dumping.
- `dump`
  Writes a C-like textual representation of the recorded program. It tracks output line/column and can synthesize `recording::location` objects tied to dump positions when `update_locations` is enabled.
- `reproducer`
  Specialized dump writer that emits standalone libgccjit C source recreating the recorded API sequence. It maintains stable identifiers through `m_map_memento_to_identifier`, a uniqueness set, and an internal temporary allocator.
- `allocator`
  Simple scoped heap for strings used during reproducer generation.
- Builtin/type helpers
  `get_type`, `get_int_type`, `new_function_type`, `get_builtins_manager`, `get_builtin_function`, and `get_target_builtin_function` lazily construct or memoize reusable type/function descriptions across a context family.

## Control Flow

The dominant lifecycle is:

1. Client-facing libgccjit APIs call into `recording::context`/`recording::function`/`recording::block` constructors such as `new_function`, `new_global`, `new_call`, `add_assignment`, or `end_with_return`.
2. Each created object is pushed into `context::record`, which appends it to `m_mementos` in creation order. Some objects are also indexed in side collections like `m_functions` or `m_globals`.
3. Before compile, `context::compile` or `compile_to_file` logs options, rejects incompatible target-info usage, and invokes `validate`.
4. `validate` recursively checks parent contexts first, then function-level invariants. `function::validate` verifies non-void functions are not empty, every block is terminated, and optionally that all blocks are reachable from the entry block.
5. If validation passes, a `playback::*` replayer is created (`compile_to_memory`, `compile_to_file`, or `populate_target_info`), and `context::replay_into` recursively replays parent contexts before this context. Each memento materializes a playback counterpart via its `replay_into` override.
6. After replay, the playback context performs the actual compilation work and returns a `result`, writes an output file, or captures target info.

Secondary flows:

- `dump_to_file` emits a readable C-like view by serializing compound declarations, globals, functions, and top-level asm in a deterministic order.
- `dump_reproducer_to_file` walks the context ancestry, emits context setup/options, and then calls `write_reproducer` on every memento to rebuild the API sequence as compilable C source.
- `function::dump_to_dot` renders CFG structure by asking each block for node and edge descriptions.
- `disassociate_from_playback` clears cached playback object pointers after a replay so later compilations do not reuse stale GC-managed objects.

## Dependencies

- Internal GCC/libgccjit headers:
  `jit-recording.h` defines the recording classes and interfaces implemented here.
  `jit-playback.h` provides the `replayer` and playback object APIs consumed during replay.
  `jit-builtins.h` supplies builtin management and target builtin type metadata.
- GCC infrastructure:
  `auto_vec`, `vec`, `hash_map`, `hash_set`, `pretty_printer`, `JIT_LOG_SCOPE`, `gcc_assert`, `gcc_unreachable`, target type-size macros, diagnostics helpers, and memory/string helpers such as `xstrdup`, `xvasprintf`, `vasprintf`.
- Standard C/C++ facilities:
  file I/O (`fopen`, `fclose`, `fwrite`, `fflush`), formatted output, `std::string`, `std::vector`, `std::pair`, and `std::stringstream`.

## Integration Points

- Upstream API layer
  This file is the implementation backing many post-error-checking libgccjit entry points such as `gcc_jit_context_get_type`, `gcc_jit_context_new_function`, `gcc_jit_block_add_assignment`, `gcc_jit_context_compile`, and dump/reproducer APIs.
- Playback/compiler layer
  Nearly every concrete memento’s `replay_into` converts recording-time references into playback-time objects using helper bridges like `playback_location`, `playback_string`, and per-type `playback_*` accessors.
- Parent/child contexts
  Context ancestry is semantically important: replay and validation recurse to parents first, options are inherited at construction time, command-line/driver options are appended parent-first, and builtin/type caches are shared through the top-level ancestor.
- Diagnostics/logging
  Errors accumulate in `m_first_error_str`/`m_last_error_str`, may print to stderr depending on inner options, and are visible to callers via `get_first_error`/`get_last_error`.
- Debug artifact generation
  Dump files, reproducer files, and dot graphs are all generated from the same recorded model, making this file central to observability and testcase reduction.

## Risks

- Replay cost scales with ancestry depth because each child replay fully replays all ancestors again; the file explicitly documents this as suboptimal and tied to difficult GC/lifetime constraints.
- Correctness depends on strict memento ordering. The reproducer has special handling for synthetic dump-generated locations because some references can appear before the location memento that names them.
- Validation is selective rather than exhaustive. It checks empty non-void functions, terminated blocks, and reachability, but many semantic mismatches are deferred to playback/later compiler stages.
- `get_int_type` hard-fails with `gcc_unreachable` for unsupported integer widths, so unexpected size requests become internal-fatal rather than recoverable diagnostics.
- `get_target_builtin_function` prints directly to stderr and returns `NULL` on lookup failure instead of routing through `add_error`, creating a different failure path from most of the file.
- Block reachability marking mutates `m_is_reachable`; correctness relies on object state being used consistently across validations/replays.
- Some reproducer identifiers are derived from debug strings. Extremely long or colliding names are handled, but the mechanism still couples reproducer readability to debug-string quality and identifier sanitization.

## Test/Build Signals

- The file contains multiple built-in self-observation paths useful for testing:
  `dump_to_file`, `dump_reproducer_to_file`, and `function::dump_to_dot` all expose serializations that can be diffed in regression tests.
- Validation emits clear diagnostics for important structural failures:
  unterminated blocks, unreachable blocks, duplicate parameters within a function signature, invalid option enums, and illegal compile-after-target-info usage.
- Logging support is extensive:
  `log_all_options` records string/int/bool/inner-bool options before compilation or target-info population, which is useful for reproducing configuration-sensitive failures.
- Reproducer generation is explicitly intended for testcase minimization, which is a strong signal that this file is part of the project’s debugging and bug-reporting workflow.
- The file is build-critical for libgccjit itself:
  it wires high-level API recording to playback compilation, so breakage here would likely surface as widespread libgccjit compile/runtime failures rather than isolated feature regressions.
