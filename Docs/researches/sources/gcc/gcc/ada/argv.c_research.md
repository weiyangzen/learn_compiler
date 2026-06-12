# Research: sources/gcc/gcc/ada/argv.c

## Purpose

`argv.c` implements GNAT's basic C-side access to command-line arguments and environment variables. The same interface supports both runtime use (`Ada.Command_Line`, `Ada.Command_Line.Environment`) and compiler-side use through saved `gnat_arg*` state.

## Important APIs/data structures

- Global state:
  - `int gnat_argc`
  - `char **gnat_argv`
  - `char **gnat_envp`
- Exported functions:
  - `__gnat_arg_count`
  - `__gnat_len_arg`
  - `__gnat_fill_arg`
  - `__gnat_env_count`
  - `__gnat_len_env`
  - `__gnat_fill_env`
- On Windows, `#define gnat_envp (environ)` keeps the environment pointer synchronized with a possibly reallocated process environment.

## Control flow

- Startup/binder code is expected to populate the global `gnat_arg*` state.
- `__gnat_arg_count` returns the stored argument count directly.
- `__gnat_len_arg` and `__gnat_fill_arg` guard against null `gnat_argv`.
- `__gnat_env_count` walks the null-terminated environment vector until it hits a null pointer.
- `__gnat_len_env` and `__gnat_fill_env` mirror the argument helpers for environment entries.

Copies are length-based `memcpy` operations, so the caller is expected to allocate buffers of the exact known length and handle termination separately.

## Dependencies

- In runtime builds: `runtime.h`, `stdlib.h`, and `string.h`.
- Outside runtime builds: `config.h` and `system.h`.
- Includes `adaint.h` unless `LIGHT_RUNTIME` is defined.
- Depends on binder-generated or startup code to initialize the saved globals.

## Integration points

- Backing implementation for Ada packages that expose command-line and environment access.
- Compiler-side comments note that `toplev` may modify `gnat_argc` and `gnat_argv`, and the `Osint` package consumes these routines in that mode.
- `Makefile.rtl` includes `argv.o` in `LIBGNAT_OBJS`, making it part of the standard runtime C support set.

## Risks

- Like the LynxOS-specific variant, `__gnat_fill_arg` and `__gnat_fill_env` copy raw bytes without appending a null terminator.
- `__gnat_env_count` assumes `gnat_envp` is valid and null-terminated; unlike the length/fill helpers, it has no null-pointer guard before indexing.
- Shared mutable globals make this interface simple but tightly coupled to startup/binder conventions.

## Test/build signals

- Windows-specific `gnat_envp` remapping is a clear platform behavior signal.
- The file has no embedded tests; correctness is mostly exercised indirectly through command-line/environment Ada packages and compiler option handling.
- Inclusion in `LIBGNAT_OBJS` means any normal runtime build compiles and links this unit.
