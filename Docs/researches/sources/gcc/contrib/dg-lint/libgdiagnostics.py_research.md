# Research: sources/gcc/contrib/dg-lint/libgdiagnostics.py

## Purpose
This module provides Python `ctypes` bindings for GCC's `libgdiagnostics` shared library. It wraps the low-level C API and exposes a more Pythonic `Manager`/`Diagnostic` interface used by `dg-lint`.

## Important APIs/Data Structures
Low-level opaque structure declarations include `c_diagnostic_manager`, `c_diagnostic`, `c_diagnostic_file`, and `c_diagnostic_physical_location`. Constants model diagnostic levels and colorization policy. The higher-level `Manager` class exposes file/location creation, sink registration, and grouped diagnostics; `Diagnostic` provides location-setting, fix-it hints, and fluent `emit()`/`at()` helpers.

## Control Flow
Module import eagerly loads `libgdiagnostics.so` and libc `stderr`, then configures `argtypes`/`restype` for many C entrypoints. Consumers instantiate `Manager`, attach sinks, create locations, start `Diagnostic` objects, and finish them through `emit()` or `finish()`. `Manager.make_group()` wraps `begin_group`/`end_group` with a context manager for grouped diagnostics.

## Dependencies
The only Python-level dependencies are `ctypes` and `contextlib.contextmanager`, but successful import requires the external shared library `libgdiagnostics.so` and a libc exposing `stderr`. The wrapper also assumes the C library exports functions matching the configured signatures.

## Integration Points
`dg-lint` is the direct consumer in this subset. The `add_sink_from_spec()` surface and explicit file/location APIs suggest the module is meant for other GCC Python tooling that wants GCC-style diagnostics without shelling out to compiler binaries.

## Risks
Import-time shared-library loading means failure happens immediately if the library is absent or incompatible. One binding inconsistency is visible in-file: `Manager.add_text_sink()` calls `cdll.diagnostic_manager_add_text_sink`, but that function's signature is not declared alongside the others. Variadic handling in `diagnostic_finish` is also marked `FIXME`, so argument-type mismatches could surface at runtime.

## Test/Build Signals
There is no direct test file for this binding. The main signals are successful library loading, successful sink creation, and correct diagnostic emission when exercised by `dg-lint`. Inline `FIXME` comments identify incomplete binding coverage and therefore likely maintenance hot spots.
