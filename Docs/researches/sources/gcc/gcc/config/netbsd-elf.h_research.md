# Research: sources/gcc/gcc/config/netbsd-elf.h

## Purpose
This header collects NetBSD ELF-specific driver specs. It specializes startup files, end files, link options, and extra spec registrations for NetBSD targets using ELF.

## Important APIs/data structures
- `NETBSD_OS_CPP_BUILTINS_ELF()`: currently just forwards to `NETBSD_OS_CPP_BUILTINS_COMMON()`.
- `NETBSD_STARTFILE_SPEC` and `NETBSD_ENDFILE_SPEC`: choose `crt0`, `gcrt0`, `crtbegin*`, `crtend*`, `crti`, and `crtn` variants based on `-shared`, `-static`, `-pie`, `-pg`, and `-p`.
- `NETBSD_LINK_LD_ELF_SO_SPEC` and `NETBSD_LINK_SPEC_ELF`: control linker flags such as `-shared`, `-Bsymbolic`, entry point selection, `-static`, and the runtime linker path.
- `NETBSD_SUBTARGET_EXTRA_SPECS`: registers the named spec fragments for use elsewhere.
- `USE_LD_AS_NEEDED`: enabled when `HAVE_LD_AS_NEEDED` is available.

## Control flow
There is no C++ control flow; GCC’s driver spec interpreter consumes the spec strings at link-driver time. Conditionals are encoded in spec language rather than C logic.

## Dependencies
- Depends on macros defined elsewhere: `NETBSD_OS_CPP_BUILTINS_COMMON`, `NETBSD_CPP_SPEC`, `NETBSD_ENTRY_POINT`.
- Depends on the GCC driver spec engine and available startup objects in the target sysroot.

## Integration points
- Included by target configuration headers for NetBSD ELF variants.
- Controls how `gcc` assembles the final linker invocation for C/C++ and other front ends targeting NetBSD ELF.

## Risks
- Spec strings are fragile: a small typo can break startup object selection or linker behavior.
- Hard-coded `/usr/libexec/ld.elf_so` assumes the standard NetBSD runtime linker location.
- Changes in PIE/static/shared conventions must be mirrored here to avoid startup/link regressions.

## Test/build signals
- Best validated by `gcc -dumpspecs`, driver tests, and link tests across `-static`, `-shared`, `-pie`, and profiling combinations.
- The `HAVE_LD_AS_NEEDED` branch signals coupling to linker feature detection at configure time.

