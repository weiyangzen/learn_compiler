# Research: sources/gcc/gcc/jit/notes.txt

## Purpose

`notes.txt` is an architectural flow sketch for libgccjit rather than executable code. It documents the intended end-to-end control path from client API calls, through recording and playback, into GCC’s compilation pipeline, and back out through dynamic loading and symbol lookup. Its value is in showing subsystem boundaries, mutex/GC constraints, and the lifecycle of temporary artifacts.

## Important APIs/Data Structures

- The document is organized around major runtime actors rather than class definitions:
  - client code
  - generated code
  - `libgccjit.so`
  - JIT API frontend (`libgccjit.cc`)
  - `jit-recording.cc`
  - playback context code (`jit-playback.cc`)
  - GCC entrypoints such as `toplev::main`, `langhook:parse_file`, `langhook:write_globals`, `toplev::finalize`
  - external process/toolchain steps `as`, `ld`, `dlopen`, `dlsym`, `dlclose`
- It highlights two implicit data structures:
  - recorded API calls / IR accumulated in the recording context
  - temporary filesystem outputs, including assembler and a shared object such as `"fake.so"`

## Control Flow

- The file lays out the compile lifecycle in sequence:
  1. Client API calls enter `libgccjit.cc`, which error-checks and forwards to `jit-recording.cc`.
  2. `gcc_jit_context_compile` starts `recording::context::compile`, then `playback::context::compile`.
  3. Playback acquires a mutex, creates a temp directory, and enters `toplev::main`.
  4. GCC invokes `langhook:parse_file`; the JIT language hook replays recorded API calls in `jit-playback.cc` to build functions, types, and expression trees.
  5. Each function is postprocessed and finalized through `cgraph_finalize_function`.
  6. GCC later invokes `langhook:write_globals`, leading into `finalize_compilation_unit` and then the middle-end/backend.
  7. After `toplev::main`, `toplev::finalize` purges internal state.
  8. For in-memory compilation, playback converts assembler into a shared object through embedded driver logic, invoking `as` and `ld`.
  9. The shared object is loaded with `dlopen`, wrapped in a JIT result, and the mutex is released.
  10. Client code resolves symbols with `gcc_jit_result_get_code` via `dlsym` and later unloads with `gcc_jit_result_release` via `dlclose`.
- The diagram marks “No GC in here” regions around playback and tree-building phases, signaling that these paths assume GC stability or avoidance.
- Tempdir cleanup is conditional: when debug info is requested, cleanup may be deferred until `gcc_jit_result_release`.

## Dependencies

- The architecture depends on both internal GCC compilation hooks and external toolchain/runtime facilities:
  - GCC toplevel and langhook entrypoints
  - `cgraph_finalize_function`
  - assembler and linker invocations
  - dynamic loader primitives `dlopen`, `dlsym`, `dlclose`
- It also depends on serialization from recording to playback, though the detailed data structures live outside this text file.

## Integration Points

- `libgccjit.cc` is shown as the validated API boundary.
- `jit-recording.cc` and `jit-playback.cc` are the central internal integration layers.
- GCC front-end hook integration is explicit through `parse_file` and `write_globals`.
- Toolchain integration is explicit through driver-mediated assembler/linker execution.
- Debugger integration appears indirectly through delayed cleanup when debug info is enabled.

## Risks

- The mutex around playback implies concurrency sensitivity; global GCC compiler state likely requires serialized compilation.
- The explicit “No GC in here” notes indicate that unexpected GC interactions in these phases could be catastrophic.
- Temporary-file and shared-object lifecycle management is subtle, especially when cleanup is delayed for debugger friendliness.
- The architecture mixes in-process compilation state with subprocess tool invocations and dynamic loading, increasing failure modes across platforms and environments.
- The note says `toplev::main` is used “for now”, which suggests the integration point is pragmatic rather than final and may be refactored.

## Test/Build Signals

- The file names specific observable stages that are natural test probes:
  - recording API call capture
  - playback IR reconstruction
  - function finalization
  - assembler/linker invocation
  - symbol lookup and unload behavior
- The delayed tempdir cleanup when debug info is enabled is an explicit behavior worth regression testing.
- The diagram makes clear that compile-to-memory is not purely in-memory; it still passes through assembler/linker and a shared object, which is an important build-environment signal.
