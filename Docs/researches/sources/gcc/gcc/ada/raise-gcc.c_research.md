# Research: sources/gcc/gcc/ada/raise-gcc.c

## Purpose
`raise-gcc.c` is GNAT's main integration layer with GCC/libgcc unwinding. It implements Ada personality routines, exception-class matching, cleanup unwinding hooks, C++ interop support, and SEH bridging where applicable.

## Important APIs/data structures
- Wrapper APIs `__gnat_Unwind_RaiseException` and `__gnat_Unwind_ForcedUnwind`.
- Personality entry points `__gnat_personality_v0`, `__gnat_personality_sj0`, and the internal/shared `PERSONALITY_FUNCTION`.
- SEH entry point `__gnat_personality_seh0` on Windows SEH targets.
- `region_descriptor` captures LSDA/call-site/action/ttype decoding state.
- `action_descriptor` and `enum action_kind` describe whether a frame contributes nothing, a cleanup, a handler, or an unhandled-exception catch.
- C++ interop helpers such as `__gnat_get_cxx_exception_type_info` and `__gnat_obtain_caught_object`.

## Control flow
The core path is `personality_body`. It decodes LSDA metadata for the current frame, derives the IP, scans call-site/action tables, and classifies the frame action. In phase 1 it either continues unwinding or reports `_URC_HANDLER_FOUND`; in phase 2 it programs the landing pad registers/IP via `setup_to_install` and returns `_URC_INSTALL_CONTEXT`. Matching distinguishes native Ada exceptions, foreign exceptions, and optional C++ types. Separate target branches adapt to DWARF, SJLJ, ARM EHABI, and Windows SEH. The SEH wrapper can transform hardware faults into GCC-style exceptions before delegating to the GCC-specific handler.

## Dependencies
- Depends on `raise.h`, target runtime headers, `unwind.h`/`unwind-generic.h`, and `unwind-pe.h`.
- Imports many Ada-side services: current-exception setup, notification hooks, exception metadata queries, and signal-handler occurrence creation.
- Optional C++ interop depends on `GNAT.CPP_Exception` support and `std::type_info`-compatible metadata.

## Integration points
- Central handshake point between Ada exception propagation and the platform unwinder.
- Consumed by binder/runtime-generated code through the exported personality symbols.
- Interacts with signal/SEH machinery so synchronous faults can become Ada exceptions.
- Supplies exception-size metadata used by C++-interop support code.

## Risks
- This file is ABI-sensitive: LSDA decoding, register conventions, unwinder callbacks, and SEH conventions must exactly match each target.
- Subtle bugs manifest as misunwind, skipped cleanups, wrong handler selection, or corrupted current-exception state.
- The foreign/C++ matching paths are feature-gated and easy to regress when toolchain behavior changes.

## Test/build signals
- Build signals are per-target compilation across DWARF, SJLJ, ARM EHABI, and SEH configurations.
- Runtime signals include exception propagation, cleanup execution, handled/unhandled notification behavior, foreign exception matching, and synchronous fault conversion during task or signal unwinding.
