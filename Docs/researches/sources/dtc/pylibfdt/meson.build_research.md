# Research: sources/dtc/pylibfdt/meson.build

## Purpose
This Meson file builds the Python bindings for `libfdt` using SWIG and the discovered Python interpreter/toolchain.

## Important APIs/Data Structures
- `custom_target('swig', ...)` generates `libfdt.c` and `libfdt.py` from `libfdt.i`.
- `py.extension_module('_libfdt', ...)` builds the compiled Python extension.
- `nowarn_gen` selectively suppresses warnings commonly emitted from generated SWIG output.

## Control Flow
The script runs SWIG with the `libfdt` include path, installs the generated Python module pieces into the Python site directory, and then compiles the C extension against `libfdt` and the Python development dependency.

## Dependencies
It depends on variables and tools prepared by the parent Meson file: `py`, `swig`, `cc`, and `libfdt_dep`.

## Integration Points
This subdir is entered only when Python bindings are enabled and supported by the host build. It packages the same `libfdt` C API exposed by `libfdt.h` for Python consumers.

## Risks
Generated-code warning suppression is necessary but can hide some issues. The binding build also depends on SWIG behavior and is disabled for cross builds in the parent script, so it may not cover all environments equally.

## Test/Build Signals
The main signal is successful SWIG generation and extension compilation. Installation path handling is also significant because one output is pure Python and the other is platform-specific.
