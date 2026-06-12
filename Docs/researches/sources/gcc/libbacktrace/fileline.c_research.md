# Research: sources/gcc/libbacktrace/fileline.c

## Purpose
`fileline.c` is the format-agnostic front door for file/line and symbol resolution in `libbacktrace`. It lazily discovers the current executable path, invokes the platform-selected `backtrace_initialize(...)` backend once, caches the resulting callbacks in `struct backtrace_state`, and exposes the public `backtrace_pcinfo(...)` and `backtrace_syminfo(...)` APIs.

## Important APIs/Data Structures
- `fileline_initialize(...)`: private lazy initializer that locates the executable and dispatches to `backtrace_initialize(...)`.
- `backtrace_pcinfo(...)`: public API that resolves a program counter to file, line, and function information via `state->fileline_fn`.
- `backtrace_syminfo(...)`: public API that resolves a program counter to symbol metadata via `state->syminfo_fn`.
- `backtrace_syminfo_to_full_callback(...)` and `backtrace_syminfo_to_full_error_callback(...)`: adapter functions that let symbol-only backends satisfy a `backtrace_full_callback`.
- `struct backtrace_state` from `internal.h`: holds the executable filename, cached callbacks/data, thread-safety mode, and initialization-failure flag.
- `struct backtrace_call_full`: small bridge object for the symbol-to-full fallback path.

## Control Flow
`fileline_initialize(...)` first checks whether initialization already failed or a fileline callback is already cached. In threaded mode it uses atomic loads; otherwise it reads state directly. If no callback exists yet, it tries a sequence of executable-path discovery mechanisms: `state->filename`, `getexecname()`, `_pgmptr`, `/proc/self/exe`, `/proc/curproc/file`, `/proc/<pid>/object/a.out`, two `sysctl` variants, `_NSGetExecutablePath`, `GetModuleFileNameA`, and `shl_get_r` on HP-UX.

Once a candidate filename opens successfully through `backtrace_open(...)`, the function calls the backend `backtrace_initialize(...)`, which is implemented by the format-specific file compiled for the target platform (`elf.c`, `macho.c`, or another backend). On success it caches the returned `fileline_fn`; on failure it sets `fileline_initialization_failed` so later calls avoid repeated expensive probing. Threaded mode uses atomic stores and accepts the possibility that duplicate concurrent initialization may leak one data set.

`backtrace_pcinfo(...)` and `backtrace_syminfo(...)` are thin wrappers: both call `fileline_initialize(...)`, bail out if initialization failed, and then dispatch to the cached callback. The symbol-to-full adapter helpers are used by lower layers when only symbol tables are available and no DWARF line data exists.

## Dependencies
- `config.h` feature tests for per-platform executable-path discovery.
- Platform APIs such as `sysctl`, `_NSGetExecutablePath`, `GetModuleFileNameA`, `shl_get_r`, `getpid`, and procfs path conventions.
- Internal library helpers from `internal.h`: atomics, `backtrace_open`, `backtrace_alloc/free`, `backtrace_initialize`, and callback typedefs.
- Public callback signatures from `backtrace.h`.

## Integration Points
- This file is the caller-facing shim above all object-format backends. Every `backtrace_pcinfo(...)`/`backtrace_syminfo(...)` request flows through it.
- It relies on `state->filename` when the embedding program provided an explicit executable path, but can fall back to OS probing if that is absent.
- It caches `fileline_fn` and trusts the backend to populate `state->syminfo_fn`, `state->fileline_data`, and `state->syminfo_data`.
- The symbol-to-full adapter integrates with backends such as `elf.c` that can return function names even when no DWARF line records are present.

## Risks
- Executable-path discovery is highly platform-specific and ordered. A wrong earlier match can poison initialization for the whole process because failures are cached.
- Threaded initialization intentionally trades correctness for simplicity: duplicate parallel initialization can leak backend-owned data.
- Backends report errors through callbacks during initialization, so callers may see platform/path-specific diagnostics that reflect probing order rather than the final root cause.
- `backtrace_syminfo(...)` assumes the backend installed `state->syminfo_fn` as part of the same initialization sequence; a partially initialized backend would break this contract.

## Test/Build Signals
- Build behavior depends on configure probes such as `HAVE_KERN_PROC_ARGS`, `HAVE_MACH_O_DYLD_H`, `HAVE_WINDOWS_H`, and `HAVE_DECL__PGMPTR`.
- The control path is easy to unit-test with mocked `backtrace_state` plus forced backend failures because success/failure is concentrated in `fileline_initialize(...)`.
- Error strings such as `"failed to read executable information"` and `"libbacktrace could not find executable to open"` are stable signals for negative-path tests.
