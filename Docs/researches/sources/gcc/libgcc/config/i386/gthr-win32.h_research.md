# Research: sources/gcc/libgcc/config/i386/gthr-win32.h

## Purpose
Defines the Win32 GCC threading backend for both libgcc/libstdc++ and, under `_LIBOBJC`, the Objective-C runtime. It maps gthread operations onto Win32 threads, TLS, critical sections, and Vista condition variables while documenting Windows-specific caveats.

## Important APIs/Data Structures
- The `_LIBOBJC` section provides direct thread, mutex, TLS, and priority hooks for the Objective-C runtime.
- The generic section declares stand-in Win32 types, thread/key/mutex/cond typedefs, and inline wrappers over `__gthr_win32_*` implementations.
- Feature macros gate condition support and visibility of raw Win32 APIs.

## Control Flow
The header first handles the Objective-C-specific backend, then the generic runtime path. In the generic path it either routes calls to out-of-line stubs or expands the full inline implementation depending on configuration macros.

## Dependencies
Depends on Win32 APIs, optional MinGW TLS-destructor support, and the companion `gthr-win32*.c` implementation files.

## Integration Points
This is the central GCC runtime threading contract for native Windows targets.

## Risks
The biggest documented risk is ignored TLS destructors on generic Windows ports, which can leak per-thread EH state; mixed inline/out-of-line implementations also make ODR and ABI skew easy to introduce.

## Test/Build Signals
Build signal is successful compilation in both generic and `_LIBOBJC` modes. Runtime signal is correct TLS, mutex, condition-variable, and thread behavior on supported Windows versions.
