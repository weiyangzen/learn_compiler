# Research: sources/gcc/gcc/config/vxworks-dummy.h

## Purpose
This header provides safe fallback definitions for VxWorks target macros when non-VxWorks code includes shared target logic that expects them. It prevents accidental undefined-macro use and turns misuse of VxWorks-only symbol macros into hard failures.

## Important APIs/data structures
- Boolean-like target macros: `TARGET_VXWORKS`, `TARGET_VXWORKS7`, `TARGET_VXWORKS64`, `TARGET_VXWORKS_RTP`, `TARGET_VXWORKS_VAROFF`, `TARGET_VXWORKS_GOTTPIC`.
- Trap macros: `VXWORKS_GOTT_BASE` and `VXWORKS_GOTT_INDEX`, both expanding through `gcc_unreachable()`.

## Control flow
There is no runtime control flow. The header is purely preprocessor scaffolding: each macro is defined only if absent already, defaulting to false or zero. The GOTT symbol macros intentionally abort if evaluated outside a real VxWorks configuration.

## Dependencies
The header assumes `gcc_unreachable()` is available from GCC support headers. Otherwise it is standalone and designed to be included broadly without pulling in VxWorks-specific runtime headers.

## Integration points
Real VxWorks target headers such as `vxworks.h` override these defaults. Shared backend code can include this dummy layer to compile across targets without surrounding every VxWorks reference with `#ifdef`s.

## Risks
The main risk is silent feature disablement: code can compile with VxWorks behavior disabled if the real target header was not included when intended. The `gcc_unreachable()`-backed symbol macros mitigate the more serious class of accidental runtime use.

## Test/build signals
Good signals are cross-target builds that include VxWorks-aware code paths while targeting non-VxWorks ports. Preprocessor tests or compile-only tests can verify defaults and ensure real VxWorks ports override them.
