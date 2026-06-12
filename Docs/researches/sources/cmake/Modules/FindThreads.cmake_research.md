# Research: sources/cmake/Modules/FindThreads.cmake

## Purpose
This module abstracts platform-specific thread enablement, deciding whether a project needs no extra flags, a thread library such as `-lpthread`, or the compiler/linker flag `-pthread`. It exists to make thread-capable builds portable across Unix, Windows, and several legacy systems.

## Important APIs/Data Structures
- Result variables: `Threads_FOUND`, `CMAKE_THREAD_LIBS_INIT`, `CMAKE_USE_PTHREADS_INIT`, `CMAKE_USE_WIN32_THREADS_INIT`, `CMAKE_HP_PTHREADS_INIT`.
- Imported target: `Threads::Threads`.
- Internal macros: `_threads_check_libc`, `_threads_check_lib`, `_threads_check_flag_pthread`.
- Probe source `PTHREAD_C_CXX_TEST_SOURCE` and `try_compile` use of `CheckForPthreads.c`.

## Control Flow
The module first verifies that either C or CXX is enabled, then compiles a pthread smoke test against libc. If that fails, it optionally prefers `-pthread`, checks several library names (`pthreads`, `pthread`, `thread`, `cma` on HP-UX), and finally applies platform overrides for Windows, OSF1, Cygwin, and MSYS. Once a viable mode is found, it creates `Threads::Threads`, attaching `-pthread` as compile options when needed and linking `CMAKE_THREAD_LIBS_INIT` when non-empty.

## Dependencies
- Probe modules: `CheckLibraryExists`, `CheckIncludeFile*`, `Check*CSourceCompiles`.
- `FindPackageHandleStandardArgs`.
- Toolchain support for compile/link probes.

## Integration Points
Projects should link `Threads::Threads` instead of hardcoding flags. The module also feeds CMake’s broader platform logic through the conventional `CMAKE_*THREAD*` variables that older modules still consume.

## Risks
This module depends on compile/link probes, so cross-compiling environments or heavily restricted toolchains can produce misleading failures. The `-pthread` decision is compiler-sensitive, and platform special cases preserve legacy behavior that may surprise modern users.

## Test/Build Signals
Signals come from compile checks, `check_library_exists`, and `try_compile` success for `-pthread`. Final package success is `find_package_handle_standard_args(Threads ...)`, and imported target correctness depends on whether flags or libraries were attached consistently.
