# Research: sources/gcc/gcc/config/i386/uintrintrin.h

## Purpose
This header exposes user-interrupt intrinsics for x86-64 targets in GCC. It wraps the architectural enable/disable, send, and test operations and defines the interrupt-frame layout visible to C code.

## Important APIs/Data Structures
The main data structure is `struct __uintr_frame`, which holds interrupted `rip`, `rflags`, and `rsp` values. The exported APIs are `_clui`, `_stui`, `_senduipi`, and `_testui`, mapping to the corresponding `__builtin_ia32_*` user-interrupt builtins.

## Control Flow
The entire header is gated by `__x86_64__`; on 32-bit targets it exports nothing beyond the include guard. Within 64-bit mode it conditionally enables `target("uintr")`, defines the frame structure and wrappers, then pops the target options.

## Dependencies
Dependencies include `x86gprintrin.h`, the `uintr` target feature, x86-64 mode, and backend builtins for the user-interrupt operations. The frame structure also assumes the architectural interrupt state layout used by the underlying ISA feature.

## Integration Points
`sources/gcc/gcc/config/i386/x86gprintrin.h` includes this header. The wrappers are intended for low-level runtime or systems code that already manages OS and hardware support for user interrupts.

## Risks
Because the header only exposes raw architectural operations, most correctness requirements are external: OS enablement, privilege rules, and correct interrupt handler setup. The `struct __uintr_frame` layout is also a compatibility point, so any mismatch with the backend or ABI expectations would be serious.

## Test/Build Signals
The strongest build signals are the `__x86_64__` outer guard and the `target("uintr")` push/pop. Useful testing should cover both 64-bit-enabled and 32-bit-excluded builds, plus execution tests on environments that actually support user interrupts.
