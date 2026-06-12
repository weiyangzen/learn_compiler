# Research: sources/gcc/gcc/jit/jit-playback.h

## Purpose
`jit-playback.h` declares the internal playback object model for libgccjit. It defines the replay context interface, the GC-managed wrapper hierarchy around GCC trees, compilation mode subclasses, helper structs for switch/asm construction, and the global handles used by the fake frontend during JIT compilation.

## Important APIs/Data Structures
- `namespace playback` contains the full internal replay type system.
- `class context : public log_user` is the abstract replay engine. Key responsibilities include:
  - object creation (`new_*` methods for types, fields, functions, globals, expressions, blocks, locations)
  - option accessors and error/diagnostic forwarding
  - `replay()` and `compile()`
  - tempdir/driver/dlopen helpers
- Concrete subclasses:
  - `compile_to_memory`
  - `compile_to_file`
  - `populate_target_info`
- Wrapper hierarchy:
  - `wrapper`
  - `type`, `compound_type`
  - `field`, `bitfield`
  - `function`, `block`
  - `rvalue`, `lvalue`, `param`
  - `source_file`, `source_line`, `location`
- Small helper records:
  - `case_` for switch ranges
  - `asm_operand` for extended asm operands
- Global externs:
  - `extern playback::context *active_playback_ctxt`
  - `extern hash_map<nofree_string_hash, tree> target_builtins`

## Control Flow
The header lays out the full replay lifecycle. A recording context instantiates one of the concrete playback context subclasses. That context exposes high-level constructors mirroring the public JIT API, but each returns wrappers around GCC tree nodes rather than persistent recording mementos. After replay, `compile()` drives code generation and subclass-specific output handling. Internally, `context` also owns helper phases for location handling, dump extraction, fake command-line generation, driver invocation, and DSO loading.

`function` and `block` encapsulate deferred control-flow assembly: blocks accumulate statements locally, then `function::build_stmt_list()` linearizes them into the function body before `postprocess()` hands them to GCC. Location classes are similarly deferred wrappers that hold file/line/column data until the linemap pass creates actual `location_t` values.

## Dependencies
- Standard C++ headers `string`, `utility`, `vector`.
- GCC headers `timevar.h`, `varasm.h`.
- JIT headers `jit-recording.h` and `jit-target.h`.
- Forward-declared diagnostics types from GCC diagnostics.

## Integration Points
- [`jit-playback.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-playback.cc) implements the methods declared here.
- [`dummy-frontend.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/dummy-frontend.cc) uses `active_playback_ctxt`, replays through `context::replay()`, and relies on playback wrappers being GC-markable.
- [`jit-builtins.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-builtins.h) integrates through `context::get_builtins_manager()`.
- Public libgccjit operations are translated into this internal interface by the recording layer declared via `jit-recording.h`.

## Risks
- Many methods assume GCC tree invariants that are only validated at runtime; misuse can lead to `gcc_assert` failures.
- The exposed wrapper hierarchy must mirror recording hierarchy closely enough for `m_playback_obj` casts to stay valid, as described in [`jit-common.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-common.h).
- Because wrappers are GC-managed and often only valid during replay, storing them outside the intended phase would be unsafe.
- The `active_playback_ctxt` and `target_builtins` externs make process-global coordination explicit and non-reentrant.

## Test/Build Signals
- Build-time signal: this header must stay synchronized with the implementation in `jit-playback.cc` and the recording-side API shape in `jit-recording.h`.
- Behavioral signal: callers depend on the declared `new_*` surface to cover all public JIT operations, including less common features like vector perms, extended asm, and compile-to-file modes.
- GC signal: wrapper allocation/finalization contracts declared here are essential for leak-free replay and postprocessing.
