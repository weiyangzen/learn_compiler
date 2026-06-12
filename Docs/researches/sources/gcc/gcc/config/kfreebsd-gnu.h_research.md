# Research: sources/gcc/gcc/config/kfreebsd-gnu.h

## Purpose
This header defines the generic GNU/kFreeBSD OS personality for ELF targets. It provides builtins that advertise the kernel/runtime pairing and aliases the dynamic-linker macros to the glibc-based Linux family values.

## Important APIs/Data Structures
The key interface is `GNU_USER_TARGET_OS_CPP_BUILTINS`, which defines `__FreeBSD_kernel__`, `__GLIBC__`, standard Unix macros, and related builtin assertions. The other important pieces are `GNU_USER_DYNAMIC_LINKER`, `GNU_USER_DYNAMIC_LINKER32`, `GNU_USER_DYNAMIC_LINKER64`, and `GNU_USER_DYNAMIC_LINKERX32`, all forwarded to the corresponding glibc linker paths.

## Control Flow
Control is preprocessor- and spec-based. During preprocessing GCC executes the builtin macro block, and later driver/link spec logic that references GNU user dynamic-linker macros resolves to the glibc paths supplied here.

## Dependencies
The header depends on surrounding GNU/Linux-style config infrastructure having already defined the glibc linker macros. It does not stand alone; it is intended as an OS overlay included by target-specific headers.

## Integration Points
It integrates with both the front end and driver: user code sees the kernel/runtime builtins, and link spec composition sees kFreeBSD as a glibc-based ELF environment rather than a Linux kernel target.

## Risks
The chief risk is identity drift. The file intentionally models a hybrid environment, so mistakes in macro naming or dynamic-linker forwarding would misrepresent either the kernel side or the libc side and could change conditional compilation or runtime loader selection.

## Test/Build Signals
Signals include preprocessing tests for `__FreeBSD_kernel__` and `__GLIBC__`, plus driver-spec checks confirming the expected dynamic linker is selected for ELF links on GNU/kFreeBSD configurations.
