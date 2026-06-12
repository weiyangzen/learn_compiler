# Research: sources/gcc/gcc/config/i386/kfreebsd-gnu.h

## Purpose
This is a tiny subtarget header that selects the GNU/kFreeBSD 32-bit linker emulation and dynamic loader path for the i386 backend. It exists to supply the platform-specific constants consumed by the shared GNU user configuration logic.

## Important APIs/Data Structures
The only meaningful interfaces are `GNU_USER_LINK_EMULATION` and `GLIBC_DYNAMIC_LINKER`. They define the linker emulation name `elf_i386_fbsd` and the runtime loader location `/lib/ld.so.1`.

## Control Flow
There is no runtime logic. Other GNU-user target macros expand these constants when constructing driver specs for compilation and linking.

## Dependencies
This header depends on the generic GNU-user/Linux-style configuration framework that expects these macros to exist. By itself it is only a parameter file.

## Integration Points
It integrates with shared x86 GNU-user target headers that build `LINK_SPEC`, dynamic-linker selection, and multilib routing. The kFreeBSD variant is one concrete instantiation of that common machinery.

## Risks
Even though it is small, a wrong emulation string or loader path would produce unusable binaries or misdirect the linker. Because the values are string literals, regressions are easy to miss until link or runtime startup.

## Test/Build Signals
The best signals are link-line inspection and cross-target compile tests that verify the emitted `-m` emulation and dynamic-linker settings. End-to-end startup tests on the target OS confirm the loader path.
