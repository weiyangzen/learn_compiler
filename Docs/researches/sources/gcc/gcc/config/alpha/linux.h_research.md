# Research: sources/gcc/gcc/config/alpha/linux.h

## Purpose
This is the Alpha Linux OS overlay that defines Linux preprocessor builtins, libc capability checks, startup and end files, profiling quirks, and optional `native` CPU/tuning integration for the driver.

## Important APIs/Data Structures
- `TARGET_OS_CPP_BUILTINS()` emits Linux, Unix, POSIX, `_LONGLONG`, and `_GNU_SOURCE` macros.
- `CPP_SPEC`, `LIB_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, and `LINK_GCC_C_SEQUENCE_SPEC` shape the compiler and linker command lines.
- `TARGET_LIBC_HAS_FUNCTION` is redirected to `linux_libc_has_function`.
- `EXTRA_SPEC_FUNCTIONS`, `MCPU_MTUNE_NATIVE_SPECS`, and `DRIVER_SELF_SPECS` integrate `host_detect_local_cpu`.
- `OPTION_GLIBC_P`, `OPTION_UCLIBC_P`, `OPTION_BIONIC_P`, and `OPTION_MUSL_P` abstract libc selection from global options.

## Control Flow
- During preprocessing, the header defines Linux identity macros and conditionally enables `_GNU_SOURCE` for C++.
- Driver spec expansion selects crt objects based on `shared`, `static`, `pie`, `pg`, and fast-math options.
- If compiled on Alpha hardware, `DRIVER_SELF_SPECS` rewrites `-mcpu=native` and `-mtune=native` into explicit options via the driver helper.

## Dependencies
- Depends on GCC Linux/common spec infrastructure, libc option plumbing, and the `host_detect_local_cpu` implementation in `driver-alpha.cc`.
- Overrides defaults inherited from `alpha.h` and may be combined with `linux-elf.h` for ELF-specific link behavior.

## Integration Points
- Bridges the Alpha backend with GNU/Linux runtime conventions, startup files, and libc feature probing.
- The native CPU detection path is only enabled when the compiler itself is built for an Alpha host.
- Startup/endfile specs integrate with crtbegin/crtend and fast-math support objects.

## Risks
- The number of option branches is high; small spec mistakes can affect only narrow combinations like `shared+pie`, `profile`, or alternate libc builds.
- Profiling and prologue-fault policy overrides are Linux-specific ABI assumptions; transplanting them elsewhere would be unsafe.
- The libc-selection macros must stay consistent with GCC’s evolving Linux option model.

## Test/Build Signals
- Useful validation signals are driver tests for predefined macros, crt object ordering, fast-math startup objects, and native CPU option rewriting.
- Conditional blocks on `HAVE_LD_PIE` and `HAVE_LD_AS_NEEDED` indicate configure-time linker capability probes that should be covered by target build configuration.
