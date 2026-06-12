# Research: sources/gcc/gcc/config/pa/pa-hpux11.h

## Purpose
This header upgrades the PA HP-UX target definition for HP-UX 11.x. It expands preprocessor builtins for UNIX95/98/2003 feature levels, retunes driver specs for shared libraries and threads, sets toolchain search paths, and enables several runtime/linker capabilities specific to HP-UX 11.

## Important APIs/data structures
- Large `TARGET_OS_CPP_BUILTINS` macro keyed off C++ vs C, ISO mode, traditional preprocessing, `flag_pa_unix`, `TARGET_64BIT`, and `TARGET_SIO`.
- `CPP_SPEC` adds thread-related defines for `-mt`/`-pthread`.
- `LINK_SPEC`, `LIB_SPEC`, and `STARTFILE_SPEC` control profiling warnings, `-E`, `-z`, `__gcc_plt_call`, pthread linkage, OpenMP/OpenACC runtime linkage, and crt object selection.
- Tool locations: `MD_EXEC_PREFIX`, `MD_STARTFILE_PREFIX`, `MD_STARTFILE_PREFIX_1`.
- Capability toggles: `NEW_HP_ASSEMBLER`, 64-bit `SIZE_TYPE`/`PTRDIFF_TYPE`, `HAS_INIT_SECTION`, `LD_INIT_SWITCH`, `LD_FINI_SWITCH`, `TARGET_SOM_SDEF`, `TARGET_HPUX_11`.

## Control flow
Preprocessing control flow is the core of the file. Depending on language mode and requested UNIX conformance year, GCC defines progressively larger feature-test macro sets. Link-time control flow then chooses profiling libraries, shared/static behavior, pthreads, `-ldld`, and startup objects.

## Dependencies
- Extends `pa-hpux.h` and relies on runtime flags such as `flag_pa_unix`, `flag_iso`, `flag_isoc94`, `TARGET_SIO`, and `TARGET_64BIT`.
- Uses GCC driver/spec infrastructure and assumes HP-UX 11 tool locations and linker features are available.

## Integration points
- Base for versioned overlays `pa-hpux1111.h` and `pa-hpux1131.h`.
- Coordinates with main PA assembler and linker hooks, especially SOM behavior and exported symbol handling.
- Affects front-end visible macro environments, linker invocations, and constructor/destructor registration strategy.

## Risks
- This file is dense and policy-heavy. Wrong feature-test macro combinations can cause subtle system-header incompatibilities.
- Driver specs encode many HP-UX assumptions, including library search paths and warnings about profiling archives; stale system assumptions would break real toolchains.
- `TARGET_SOM_SDEF` and init/fini linker switch handling are ABI/toolchain sensitive.

## Test/build signals
- Signals include correct predefined macros for each `-munix=*`, thread mode, and language mode combination.
- Link tests should exercise shared vs static, pthreads, profiling, and constructor/destructor emission on HP-UX 11.
