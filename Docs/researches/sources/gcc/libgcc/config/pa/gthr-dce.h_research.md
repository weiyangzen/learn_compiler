# Research: sources/gcc/libgcc/config/pa/gthr-dce.h

## Purpose
This header implements libgcc and libobjc thread compatibility glue for DCE threads on PA targets, with a fallback to `gthr-single.h` when `_DCE_THREADS` is not enabled.

## Important APIs/Data Structures
It defines the `__gthread_*` typedefs and initialization macros, optional weak-reference wrappers around pthread APIs, `__gthread_active_p`, generic thread functions such as `__gthread_once`, key and mutex helpers, recursive mutex helpers, and a large `_LIBOBJC` section with Objective-C thread, TLS, mutex, and condition backends. Static storage includes `_objc_thread_storage` and `thread_local_storage`.

## Control Flow
The header uses preprocessor selection first: either include single-thread stubs or enable DCE thread wrappers. At runtime, many helpers branch on `__gthread_active_p()` so the same code can run with or without a usable weak-linked thread library. The Objective-C paths allocate backend mutex objects, map Objective-C priorities to DCE priorities, manage TLS through pthread keys, and return errors for condition-variable operations that remain unimplemented.

## Dependencies
It depends on DCE/POSIX-draft pthread APIs, weak reference support when available, and Objective-C runtime types and helpers when `_LIBOBJC` is defined.

## Integration Points
This header is consumed by libgcc2 and libobjc to abstract target threading primitives behind the standard GCC `gthr` interface. It is especially important for thread-safe exception support, TLS, and Objective-C runtime services.

## Risks
The DCE interface is old and non-portable, with several APIs differing from modern POSIX. Some Objective-C condition operations are explicitly unimplemented and return failure. Weak-reference mode also changes behavior depending on whether pthread symbols resolve at runtime, which can produce subtle environment-dependent differences.

## Test/Build Signals
Signals include successful compilation in both `_DCE_THREADS` and non-threaded modes, correct weak-reference resolution, mutex and TLS behavior in threaded tests, and Objective-C runtime smoke tests for thread creation, TLS, and recursive mutexes.
