# Research: sources/gcc/libcody/config.m4

## Purpose
This file defines reusable Autoconf macros for libcody’s configure-time policy. It covers maintainer mode, explicit compiler selection, C++11 enforcement, optional exception support, linker-flag probing, and runtime-checking enablement.

## Important APIs/Data Structures
- Macro definitions:
  - `NMS_MAINTAINER_MODE`
  - `NMS_CXX_COMPILER`
  - `NMS_CXX_11`
  - `NMS_ENABLE_EXCEPTIONS`
  - `NMS_LINK_OPT`
  - `NMS_ENABLE_CHECKING`
- Exported substitutions/defines:
  - `MAINTAINER`
  - `EXCEPTIONS`
  - `NMS_CHECKING`

## Control Flow
1. Configure scripts that include this file call the desired macros in sequence.
2. The macros parse `--enable-*` or `--with-*` options, validate values, and emit user-visible checks/results.
3. Compiler and linker probing logic conditionally mutates `CXX` or `LDFLAGS`.
4. `NMS_CXX_11` explicitly tests whether the current compiler already defaults to C++11 or needs `-std=c++11`.
5. `NMS_ENABLE_CHECKING` optionally defines `NMS_CHECKING` for runtime assertions.

## Dependencies
- Requires Autoconf and a configure script that invokes these macro definitions.
- Uses standard Autoconf primitives like `AC_ARG_ENABLE`, `AC_COMPILE_IFELSE`, and `AC_LINK_IFELSE`.
- Intended to be consumed by libcody’s `configure.ac`/`Makefile.in` flow.

## Integration Points
- Feeds substituted values used in `Makefile.in`.
- Determines whether sources are compiled with exceptions/RTTI and whether runtime checking macros are enabled.
- Encapsulates build-system policy separately from source code.

## Risks
- Compiler probing mutates `CXX` directly, which can surprise callers if ordering with other macros changes.
- The C++11 test checks exact standard levels in some branches; unusual compiler modes may fail unexpectedly.
- Option parsing is strict and aborts on unknown values, which is good for correctness but unforgiving for wrappers.

## Test/Build Signals
- Build signal: configure output should clearly show maintainer, exceptions, checking, and C++11 decisions.
- Toolchain compatibility problems often appear first in these macros during configure.
- `NMS_CXX_11` is especially important because libcody sources assume at least C++11 support.
