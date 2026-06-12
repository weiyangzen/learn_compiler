# Research: sources/gcc/gcc/config/dragonfly.h

## Purpose
Defines DragonFly BSD target defaults on top of GCC's generic ELF support. The file primarily configures preprocessor builtins, startup and termination CRT objects, default libraries, linker command fragments, and a few ABI-facing scalar type choices.

## Important APIs/Data Structures
- `TARGET_OS_CPP_BUILTINS()` injects `__DragonFly__`, `unix`, and BSD system assertions.
- `CPP_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LIB_SPEC`, and `LINK_SPEC` control driver command-line synthesis.
- `DFBSD_LINK_SPEC` and `DFBSD_DYNAMIC_LINKER` describe DragonFly-specific linker behavior.
- `TARGET_POSIX_IO` advertises `fcntl`-based locking support to libgcc/runtime code.

## Control Flow
This header has no executable control flow. Its "flow" is GCC driver and backend consumption of macros:
1. The driver expands `CPP_SPEC` and builtin hooks during preprocessing.
2. Link command construction selects CRT objects and `-dynamic-linker`/`-Bstatic`/`-Bshareable` behavior from the spec strings.
3. Runtime-facing code sees type and capability macros such as `WCHAR_TYPE` and `TARGET_POSIX_IO`.

## Dependencies
- Assumes GCC driver spec-string machinery.
- Uses linker feature guards like `HAVE_LD_EH_FRAME_HDR` and `HAVE_LD_AS_NEEDED`.
- Relies on generic BSD/ELF startup objects such as `crt1.o`, `crtbegin*.o`, and `crtend*.o`.

## Integration Points
- Included by DragonFly target configuration stacks beneath architecture-specific headers.
- Cooperates with generic ELF behavior by defining `OBJECT_FORMAT_ELF` rather than reimplementing ELF assembly rules.
- Affects libgcc/libstdc++ link lines through `LIB_SPEC` and `USE_LD_AS_NEEDED`.

## Risks
- Driver spec strings are dense and easy to regress when CRT naming or DragonFly loader paths change.
- `WCHAR_TYPE`/`WINT_TYPE` are ABI-significant; mismatches would break headers and libraries.
- The hardcoded dynamic linker path can drift from the OS.

## Test/Build Signals
- Build health depends on successful link-stage selection of `crt*.o` and `/usr/libexec/ld-elf.so.2`.
- Effective tests are target bootstrap, driver `-dumpspecs` inspection, and link tests covering `-shared`, `-static`, `-pie`, `-pthread`, and profiling modes.
