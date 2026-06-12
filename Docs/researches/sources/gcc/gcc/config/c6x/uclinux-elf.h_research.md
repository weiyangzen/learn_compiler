# Research: sources/gcc/gcc/config/c6x/uclinux-elf.h

## Purpose
This header specializes the C6X target for uClinux-on-ELF. It defines OS-level preprocessor builtins, startup and linker defaults, a DSBT-oriented driver self-spec, and an inline instruction-cache flush sequence used by trampoline initialization.

## Important APIs/Data Structures
The file is macro-only. The key interfaces are `TARGET_OS_CPP_BUILTINS()`, `STARTFILE_SPEC`, `UCLIBC_DYNAMIC_LINKER`, `LINK_SPEC`, `DRIVER_SELF_SPECS`, and `CLEAR_INSN_CACHE`. `CLEAR_INSN_CACHE` is the most operational piece: it emits inline asm that performs a `SYS_cacheflush` style system call using fixed C6X registers.

## Control Flow
At compile time, `TARGET_OS_CPP_BUILTINS()` injects `__uClinux__`, `linux`, and `unix` markers for front ends and headers. During linking, `STARTFILE_SPEC` selects shared versus non-shared crt objects, and `LINK_SPEC` controls shared/static/pie behavior plus the dynamic linker path. Driver processing also applies `DRIVER_SELF_SPECS`, which defaults to `-mdsbt` unless explicitly disabled. At runtime, code paths that call `CLEAR_INSN_CACHE` trigger the inline cache-flush syscall after generated trampolines are written.

## Dependencies
This header assumes `elf-common.h` has already supplied `ENDIAN_LINK_SPEC`, and it relies on generic GNU/Linux target macros such as `FPIE_SPEC`. The `CLEAR_INSN_CACHE` macro is used conditionally by `c6x_initialize_trampoline` in `c6x.cc`.

## Integration Points
`config.gcc` wires this header into the `tic6x-*-uclinux` target with `gnu-user.h` and `linux.h`. The DSBT default here matches the PIC/DSBT enforcement in `c6x_option_override` in `c6x.cc`. The trampoline path in `c6x.cc` is the most direct code-level consumer.

## Risks
This file hardcodes several environment assumptions: the uClibc dynamic linker path, the cache-flush syscall number `244`, fixed register assignments for the syscall ABI, and the default preference for DSBT. Those choices are easy to stale if the userspace or kernel ABI changes. The inline asm is also target-specific enough that mistakes will likely surface only at runtime.

## Test/Build Signals
The header is active only for the `tic6x-*-uclinux` path declared in `config.gcc`. Its effects show up in preprocessor output, link command lines, and any executable paths that use nested-function trampolines. No dedicated tests were inspected in this subset, so regressions likely appear as integration failures in uClinux target builds.
