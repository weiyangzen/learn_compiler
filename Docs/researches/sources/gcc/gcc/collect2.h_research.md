# Research: sources/gcc/gcc/collect2.h

## Purpose
`collect2.h` is the public header for the `collect2` linker-wrapper implementation. It declares a small set of entry points and shared globals used across `collect2.cc` and related utility code, especially around subprocess execution, temporary-object tracking, diagnostics, and output-file cleanup.

## Important APIs/data structures
- Process helpers: `collect_execute` and `collect_wait`.
- Utility helper: `file_exists`.
- Shared globals:
  - `c_file_name` for the discovered compiler path;
  - `temporary_obstack` and `temporary_firstobj` for temporary string/object allocation;
  - `may_unlink_output_file` to guard cleanup policy for the user's output;
  - `at_file_supplied` to record whether `@file` expansion was present.
- Logging helpers: `notice_translated` and `notice`.

## Control flow
- The header is declarative, but it defines the interface `collect2.cc` expects from its own implementation and shared utility layer.
- `collect_execute`/`collect_wait` represent the subprocess workflow used throughout the wrapper.
- `may_unlink_output_file` is a stateful coordination point: once a successful link has produced the target output, later cleanup paths may remove it if needed.

## Dependencies
- Uses `struct pex_obj` and `struct obstack`, so it assumes GCC process and obstack support.
- Diagnostic attributes rely on GCC macros such as `ATTRIBUTE_PRINTF_1`.
- The header is part of the GCC internal build and is not intended for standalone external consumers.

## Integration points
- `collect2.cc` includes this header for its own forward declarations and shared globals.
- `collect-utils.cc` overlaps with some declared process helpers, making this header part of the glue between the main wrapper and the shared execution layer.
- Any target-specific additions in the collect2 subsystem depend on these declarations staying stable.

## Risks
- The interface is small but very stateful because it exposes globals rather than encapsulated context.
- `collect_execute` in this header uses a shorter prototype than the shared `collect-utils.h` declaration; the actual active include ordering and overload expectations must stay consistent to avoid confusion during maintenance.
- Because temporary obstack state is shared, misuse across helper routines can corrupt transient strings or invalidate assumptions about object lifetime.

## Test/build signals
- Header/implementation signature consistency is the main build-time signal here.
- Integration tests that exercise subprocess execution, temp-file cleanup, and output unlink policy indirectly validate the declarations in this header.
- Any drift in global-variable naming or type definitions would surface quickly in `collect2.cc` builds because the file relies on nearly all of them.
