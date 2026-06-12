# Research: sources/gcc/gcc/ada/aux-io.c

## Purpose
Provides tiny C wrappers around stdio globals and macro-defined constants so Ada code can import them as callable symbols. The file exists because `stdin`, `stdout`, `stderr`, `SEEK_*`, `NULL`, and `fileno` are often macros or macro-like on target platforms.

## Important APIs/Data Structures
- `FILE *c_stdin(void)`, `c_stdout(void)`, `c_stderr(void)`: expose standard streams.
- `int seek_set_function(void)`, `seek_end_function(void)`: expose `SEEK_SET` and `SEEK_END`.
- `void *null_function(void)`: exposes `NULL`.
- `int c_fileno(FILE *)`: wrapper around `fileno`.
- No custom structs; the only foreign type is `FILE`.

## Control Flow
Each entry point is a single-return shim. The only conditional behavior is at compile time:
- `IN_RTS` selects runtime-local vs GCC host headers.
- `__vxworks` undefines stdio macros to avoid ABI or declaration mismatches.
- `SEEK_SET` fallback definitions are supplied if the C library omits them.

## Dependencies
- C library `stdio.h`.
- GCC configuration headers when not building inside the runtime.
- Platform C runtime behavior for `fileno` and stream globals.

## Integration Points
- Imported from Ada runtime/compiler support packages that need stable C symbols instead of macros.
- Sits next to other Ada/C bridge files like `cio.c` and `cstreams.c`.

## Risks
- Very platform-sensitive: macro undefines on VxWorks imply historical incompatibilities.
- `c_fileno` assumes `fileno` is available and compatible with `FILE *`.
- Only `SEEK_SET` and `SEEK_END` are wrapped here, so callers needing `SEEK_CUR` must come from elsewhere.

## Test/Build Signals
- Builds as a plain runtime support object; no internal self-test logic.
- A successful build on varied targets is the main signal because most behavior is compile-time portability glue.
