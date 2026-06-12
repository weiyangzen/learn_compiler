# Research: sources/gcc/gcc/ada/argv-lynxos178-raven-cert.c

## Purpose

`argv-lynxos178-raven-cert.c` is a stripped-down command-line support implementation for the Ravenscar-cert runtime on LynxOS-178. It provides minimal argument access, especially enough support for `Ada.Command_Line.Command_Name`, while defining binder-expected globals.

## Important APIs/data structures

- Global state:
  - `int gnat_argc`
  - `char **gnat_argv`
  - `char **gnat_envp`
- Exported routines:
  - `__gnat_len_arg(int arg_num)`
  - `__gnat_fill_arg(char *a, int i)`

Unlike the full `argv.c`, this file does not export argument count or environment enumeration helpers.

## Control flow

- Globals are initialized to empty defaults so binder-generated code can link against them even in minimal runtimes.
- `__gnat_len_arg` returns `strlen(gnat_argv[arg_num])` if the saved argv pointer is non-null, otherwise `0`.
- `__gnat_fill_arg` copies the selected argument into a caller buffer using `strncpy` with the source string length if `gnat_argv` is non-null.

## Dependencies

- Standard C headers `sys/types.h`, `stdlib.h`, and `string.h`.
- Binder-generated startup code that populates `gnat_argc`, `gnat_argv`, and `gnat_envp`.
- LynxOS-178 Ravenscar-cert runtime configuration, as documented in comments.

## Integration points

- Used by Ada command-line facilities in a restricted runtime profile.
- The defined globals satisfy references from binder-generated files even though the runtime only implements a subset of the full argument/environment API.
- Acts as the profile-specific alternative to the more complete `argv.c`.

## Risks

- `__gnat_fill_arg` does not append a null terminator because it copies exactly `strlen(...)` bytes; callers must already know and manage termination conventions.
- The implementation silently returns empty/does nothing when `gnat_argv` is null, which is safe but may hide initialization bugs.
- The reduced API surface means code written against the full command-line/environment interface cannot rely on this file alone.

## Test/build signals

- The source comments explicitly state the intended limited feature scope, which is a key build-profile signal.
- Successful linking against binder-generated references to `gnat_argc`, `gnat_argv`, and `gnat_envp` is the main integration check.
- No local tests or assertions are present.
