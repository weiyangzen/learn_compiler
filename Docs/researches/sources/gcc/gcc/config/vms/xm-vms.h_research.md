# Research: sources/gcc/gcc/config/vms/xm-vms.h

## Purpose
`xm-vms.h` provides host-side configuration for building GCC on OpenVMS with a Unix-style C library. It adapts process/stdio semantics, executable/object suffixes, deletion behavior, formatting of host integers/pointers under long-pointer modes, and default library search prefixes for the host tools themselves.

## Important APIs/Data Structures
- Host/environment feature macros:
  - `VMS`
  - `_POSIX_EXIT`
  - `__UNIX_FOPEN`
  - `__UNIX_FWRITE`
  - `STDC_HEADERS`
- Host file-format and naming macros:
  - `HOST_EXECUTABLE_SUFFIX ".exe"`
  - `HOST_OBJECT_SUFFIX ".obj"`
  - `DUMPFILE_FORMAT "_%02d_"`
  - `STANDARD_STARTFILE_PREFIX "/gnu/lib/"`
- Host cleanup macro:
  - `DELETE_IF_ORDINARY(NAME,ST,VERBOSE_FLAG)`
- Long-pointer host formatting:
  - `HOST_LONG_FORMAT "ll"`
  - `HOST_PTR_PRINTF "%llp"` when 64-bit pointer indicators are present.

## Control Flow
- No runtime functions are defined, but several macros embed operational behavior.
- `DELETE_IF_ORDINARY` loops while `stat` shows a regular file and repeatedly calls `unlink`, optionally reporting failures with `perror_with_name`.
- `_POSIX_EXIT`, `__UNIX_FOPEN`, and `__UNIX_FWRITE` alter libc/stdio behavior of host-built GCC tools through preprocessor-driven runtime library changes.

## Dependencies
- Assumes host build code includes POSIX-like `stat`, `unlink`, and `perror_with_name`.
- Relies on host preprocessor symbols `__INITIAL_POINTER_SIZE` or `__LONG_POINTERS` to decide formatting macros.

## Integration Points
- Affects the GCC host build, not the target program ABI directly.
- Ensures tools built on VMS behave more like Unix-hosted GCC components, especially for exit codes, stream I/O, and temporary-file cleanup.
- Complements `vms.h`, which configures target-side behavior for generated code.

## Risks
- Host and target concerns are easy to conflate; changes here can break the compiler tools on VMS even if target code generation still looks correct.
- The repeated-unlink behavior in `DELETE_IF_ORDINARY` is tailored to VMS versioned files; transplanting or modifying it without that context can introduce unexpected deletion semantics.
- Formatting macros for host pointers must stay aligned with actual host pointer mode or diagnostics/logging become misleading.

## Test/Build Signals
- Host-build signal: successful bootstrap or tool build on VMS is the main validation.
- Runtime-host signal: temp-file cleanup, stream-oriented file behavior, and POSIX-style exit codes in GCC utilities are practical behavioral checks.
- Formatting signal: host diagnostics that print pointers/long values under long-pointer mode indirectly validate `HOST_LONG_FORMAT` and `HOST_PTR_PRINTF`.
