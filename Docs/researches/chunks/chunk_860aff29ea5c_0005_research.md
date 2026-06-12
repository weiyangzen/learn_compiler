# Chunk Research: chunk_860aff29ea5c_0005

Source path: `sources/gcc/libstdc++-v3/configure`
Line range: 37710-47935

## Scope

This chunk is a middle slice of the generated libstdc++ `configure` script. It starts inside the tail of a host-specific math feature probe, immediately after a C++ declaration test for `hypotl`, and ends inside a later `modf` declaration probe. The range is not syntactically standalone shell; the surrounding `case "$host"` statement begins before this chunk and continues after it.

The visible content is Autoconf-generated shell for target/host-specific libstdc++ capability detection. It covers the tail of the Darwin-style math/stdlib checks, complete cases for `djgpp`, `freebsd`, `fuchsia`, `hpux`, GNU/Linux-family systems, `mingw32`, `netbsd/openbsd`, `qnx6.1/qnx6.2`, `tpf`, and the beginning-to-middle of the VMS case.

## APIs And Outputs

- No reusable shell function or public API is defined in this chunk. The effective API is the set of generated configuration outputs written to `confdefs.h` and shell variables consumed later by the build.
- The chunk defines many `HAVE_*` macros conditionally, including math and C library capabilities such as `HAVE_HYPOTL`, `HAVE_LDEXPL`, `HAVE_LOGL`, `HAVE_LOG10L`, `HAVE_MODFL`, `HAVE_POWL`, `HAVE_SQRTL`, `HAVE_SINCOSL`, `HAVE_FINITEL`, `HAVE_AT_QUICK_EXIT`, `HAVE_QUICK_EXIT`, `HAVE_STRTOLD`, `HAVE_STRTOF`, `HAVE_USELOCALE`, `HAVE___CXA_THREAD_ATEXIT`, `HAVE___CXA_THREAD_ATEXIT_IMPL`, `HAVE_TIMESPEC_GET`, `HAVE_SOCKATMARK`, `HAVE_SECURE_GETENV`, and `HAVE__WFOPEN`.
- It also emits platform hard-coded math macros for selected hosts, for example `HAVE_ISINF`, `HAVE_ISNAN`, `HAVE_FINITE`, float math variants, selected long-double variants, and QNX/VMS-specific math availability.
- It may define `_GLIBCXX_USE_DEV_RANDOM` and `_GLIBCXX_USE_RANDOM_TR1` in the GNU/Linux-family case.
- It may define `HAVE_TLS` after validating `--enable-tls` and proving compiler/runtime support for `__thread`.
- It assigns or augments build flags: `SECTION_FLAGS`, `SECTION_LDFLAGS`, `OPT_LDFLAGS`, `CXXFLAGS`, `CFLAGS`, `LDFLAGS`, `LIBS`, and `libm`.
- It sets and consumes Autoconf cache variables such as `glibcxx_cv_func_*_use`, `ac_cv_func_*`, `ac_cv_lib_m_sin`, and `gcc_cv_have_tls`.

## Control Flow

The dominant control flow is the surrounding host `case` dispatch. Inside each host arm, the generated script either hard-codes known capabilities or runs compile/link/run probes before appending `#define` lines to `confdefs.h`.

Most math probes use a two-stage pattern:

1. Temporarily switch to C++ mode by setting `ac_ext=cpp`, `ac_cpp`, `ac_compile`, `ac_link`, and `ac_compiler_gnu`.
2. Compile a tiny program that includes `<math.h>` and sometimes `<ieeefp.h>`, calling the candidate function to verify the declaration is visible to C++.
3. Restore C mode and, if the declaration probe succeeded, call `ac_fn_c_check_func` to verify linkable C symbol availability.
4. Append the corresponding `HAVE_*` macro only when the final C function check succeeds.

For linker options, several host cases repeat the same flow:

- Initialize `SECTION_LDFLAGS` and `OPT_LDFLAGS` if unset.
- Normalize `with_gnu_ld` from older `ac_cv_prog_gnu_ld` state when necessary.
- Run `$LD --version`, detect GNU gold, mold, or Wild, and compute `glibcxx_gnu_ld_version` with `sed` and `awk`.
- Decide whether `--gc-sections` is likely supported, then perform a C link test with `CFLAGS='-Wl,--gc-sections'`.
- If accepted and not ignored by direct `$LD --gc-sections`, prepend `-Wl,--gc-sections` to `SECTION_LDFLAGS`.
- For GNU ld on non-Cygwin/non-MinGW hosts, check `$LD -v --help` for `z relro` and set `OPT_LDFLAGS="-Wl,-z,relro"`.
- Add `-Wl,-O1` to `OPT_LDFLAGS` for GNU ld.

TLS detection is repeated in the HP-UX, GNU/Linux-family, and MinGW areas:

- Parse `--enable-tls`, accepting only `yes` or `no`.
- Reuse cached `gcc_cv_have_tls` when present.
- For cross builds, link a simple `__thread` program, then try shared/PIC link forms for Linux-like hosts.
- For native builds, run a `__thread` executable, optionally test static linking, then try pthread flags `''`, `-pthread`, and `-lpthread`.
- Run a threaded program that compares a `__thread` variable address in main and worker threads; success means TLS is distinct per thread.
- Define `HAVE_TLS` only when `enable_tls` and `gcc_cv_have_tls` are both `yes`.

## State And Side Effects

- The main persistent side effect is appending preprocessor defines to `confdefs.h`; these become config headers used by libstdc++ sources.
- The script creates and deletes many `conftest.*` files, object files, executables, core files, and temporary empty C files while probing compiler/linker behavior.
- It writes status messages to file descriptor 5 and stdout/stderr through `$as_echo`, `$as_echo_n`, and `as_fn_error`.
- It temporarily mutates `CFLAGS`, `CXXFLAGS`, `LDFLAGS`, and `LIBS` around probes, saving and restoring them via variables such as `ac_save_CXXFLAGS`, `ac_save_LIBS`, `chktls_save_CFLAGS`, and `chktls_save_LDFLAGS`.
- It can terminate configure with `as_fn_error` when link tests are disallowed under `gcc_no_link`, when `--enable-tls` has an invalid value, or when a run test is reached while cross-compiling.

## Dependencies

- Autoconf runtime helpers: `ac_fn_cxx_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_check_func`, `as_fn_error`, `$as_echo`, `$as_echo_n`, `$as_tr_sh`, and `$as_tr_cpp`.
- Toolchain variables: `CC`, `CXX`, `CPP`, `CXXCPP`, `LD`, `AWK`, compiler flags, linker flags, and `LIBS`.
- Configure state from earlier chunks: `host`, `with_gnu_ld`, `ac_cv_prog_gnu_ld`, `gcc_no_link`, `cross_compiling`, `long_double_math_on_this_cpu`, and cached `glibcxx_cv_func_*` / `ac_cv_func_*` variables.
- System headers and libraries tested in generated programs: `<math.h>`, optional `<ieeefp.h>`, `<stdlib.h>`, `<pthread.h>`, libc, libm, pthread support, and platform linker behavior.
- Later configure and Makefile generation depends on the resulting `SECTION_FLAGS`, `SECTION_LDFLAGS`, `OPT_LDFLAGS`, and `confdefs.h` macros.

## Host Cases Visible

- Tail of previous host arm: completes long-double math checks and stdlib checks through `uselocale`.
- `*djgpp`: hard-codes core math support macros.
- `*-freebsd*`: enables section flags and linker feature probes, hard-codes extensive math support, optionally long-double predicates, and checks thread exit, aligned allocation, time, socket, and locale functions.
- `*-fuchsia*`: sets only section flags in this range.
- `*-hpux*`: enables section/linker probes, hard-codes math and `strtold`, then runs TLS detection.
- `*-linux* | *-uclinux* | *-gnu* | *-kfreebsd*-gnu | *-cygwin* | *-solaris*`: performs C++ section flag probing, linker feature probing, libm detection, broad math declaration/function checks, stdlib checks, random-device feature defines, TLS detection, and several libc function checks.
- `*-mingw32*`: performs linker feature probing, math checks, allocation checks, `_wfopen` detection, and TLS detection.
- `*-netbsd* | *-openbsd*`: enables section/linker probes, hard-codes selected math support, and checks allocation, `timespec_get`, and `sockatmark`.
- `*-qnx6.1* | *-qnx6.2*`: enables section/linker probes and hard-codes selected float and long-double trig/log functions.
- `*-tpf`: hard-codes section options and math predicate support.
- `*-*vms*`: begins VMS-specific handling, explicitly avoids the generic GNU ld feature checks, then runs libm and math declaration/function probes. The requested chunk ends before the VMS math sequence completes.

## Risks And Invariants

- The chunk begins and ends inside generated probe blocks. Any chunk-level analysis or patching must preserve the surrounding `if`, `case`, and probe state outside this range.
- The repeated C++ declaration-then-C symbol pattern is important for libstdc++ headers: defining `HAVE_*` merely because the C symbol links would be insufficient when the declaration is not visible to C++.
- Several probes are fatal when `gcc_no_link=yes`; moving these blocks after a `GCC_NO_EXECUTABLES` point would break configure for no-link targets.
- Native TLS detection executes test programs and pthread code. Cross-compiling uses a separate link-only path, but accidental control-flow changes could trigger impossible run tests while cross-compiling.
- Flag restoration is fragile. The generated comments call out the fallback of setting `CFLAGS` or `CXXFLAGS` to an empty string when the variable was originally unset; incorrect edits could leak probe flags into later configuration.
- Linker detection depends on text parsing of `$LD --version` and `$LD -v --help`; new linker output formats can mis-detect `--gc-sections`, `-z relro`, or version numbers.
- Some hard-coded platform assumptions bypass runtime tests entirely. If a platform libc changes, stale `HAVE_*` definitions can cause compile or runtime failures in libstdc++.
- The visible tests `if test x"long_double_math_on_this_cpu" = x"yes"; then` compare a literal string rather than a shell variable in this generated script slice, so those conditional long-double hard-coded defines appear unreachable unless corrected elsewhere by generation logic.
- The TPF assignment `SECTION_LDFLAGS='-Wl,--gc-sections $SECTION_LDFLAGS'` stores a literal `$SECTION_LDFLAGS` because of single quotes, unlike the double-quoted appends elsewhere; this may be intentional generated output, but it is a visible portability risk.

## Unresolved Cross-Chunk References

- The surrounding `case "$host"` statement and the beginning of the current host arm are before line 37710.
- The `hypotl` declaration probe begins before this chunk; this range only includes its restoration/result/function-check tail.
- The VMS `modf` probe continues after line 47935, and later probes such as the following `powf` check are outside the requested range.
- The generated source macros in `configure.ac` or `acinclude.m4` that produced these repeated blocks are not visible here; changes should usually be made in those generator inputs instead of directly in `configure`.
- Downstream consumers of `HAVE_*`, `_GLIBCXX_USE_DEV_RANDOM`, `HAVE_TLS`, `SECTION_FLAGS`, `SECTION_LDFLAGS`, and `OPT_LDFLAGS` are outside this chunk.
- The full configure-time ordering relative to libtool setup, `GCC_NO_EXECUTABLES`, and final config header emission is outside this range.
