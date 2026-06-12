# Research: sources/gcc/gcc/config/kopensolaris-gnu.h

## Purpose
This header specializes GNU user-space configuration for kOpenSolaris targets. It overrides generic builtins to advertise the OpenSolaris kernel identity and sets the default runtime dynamic linker path.

## Important APIs/Data Structures
The main interface is the redefined `GNU_USER_TARGET_OS_CPP_BUILTINS`, which emits `__OpenSolaris_kernel__`, `__GLIBC__`, Unix standard macros, and builtin assertions. It also redefines `GNU_USER_DYNAMIC_LINKER` to `"/lib/ld.so.1"`.

## Control Flow
As an OS config header, it operates entirely through macro expansion. During preprocessing GCC runs the builtin-definition block, and during driver/link-spec composition any user of `GNU_USER_DYNAMIC_LINKER` resolves to the Solaris loader path supplied here.

## Dependencies
It depends on a surrounding config stack that already declares the generic GNU user builtins and dynamic-linker macros it overrides. The file is meant as an include-layer overlay, not a standalone target description.

## Integration Points
It affects two main paths: conditional compilation in user source through builtin macros and ELF link command construction through the dynamic-linker macro. It is the OS identity shim for GNU-on-kOpenSolaris targets.

## Risks
This is a small file, but it encodes a mixed environment just like kFreeBSD. If the kernel macro, libc macro, or loader path is wrong, user code and the link driver can diverge from the actual runtime environment.

## Test/Build Signals
Signals include preprocessing tests for `__OpenSolaris_kernel__` and `__GLIBC__`, plus link-spec checks showing `/lib/ld.so.1` as the selected runtime linker for these targets.
