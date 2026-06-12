# Chunk Research: chunk_a1cc0d4463c8_0004

Source: `sources/gcc/libstdc++-v3/configure`  
Line range: 27121-37709

## Scope

This chunk is generated Autoconf shell for libstdc++ configuration. It finishes part of iconv discovery, then enters a cross-target/non-native configuration path that hard-codes or probes C library, math library, linker, and target OS capabilities without relying on normal executable tests. Much of the latter half is repeated generated probe code for math and stdlib declarations.

## APIs And Outputs

- Emits configuration macros into `confdefs.h`, including `HAVE_ICONV`, `ICONV_CONST`, many `HAVE_*` math macros, C library macros such as `HAVE_AT_QUICK_EXIT`, `HAVE_QUICK_EXIT`, `HAVE_STRTOF`, `HAVE_STRTOLD`, and target-specific `_GLIBCXX_USE_*` macros.
- Mutates exported configure variables used by later Makefile/config header generation: `LIBICONV`, `LTLIBICONV`, `CPPFLAGS`, `LIBS`, `CFLAGS`, `CXXFLAGS`, `SECTION_FLAGS`, `SECTION_LDFLAGS`, `OPT_LDFLAGS`, `CANADIAN`, `os_include_dir`, `libm`, and cache variables such as `glibcxx_cv_func_*_use`.
- Calls generated Autoconf helper APIs: `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_try_compile`, `ac_fn_cxx_try_compile`, `ac_fn_c_check_func`, and `as_fn_error`.
- Uses shell-transformed symbol helpers (`$as_tr_sh`, `$as_tr_cpp`) when looping over function names and generating cache variable or macro names.

## Control Flow

- Lines 27121-27152 complete rpath handling for libiconv. If `rpathdirs` is non-empty, the code evaluates `hardcode_libdir_flag_spec` against either a separator-joined path list or each discovered directory, appending linker flags to `LIBICONV`. If `ltrpathdirs` is non-empty, it appends `-R` entries to `LTLIBICONV`.
- Lines 27160-27182 merge `INCICONV` into `CPPFLAGS`, expanding prefix substitutions before comparing existing elements. This avoids duplicate include flags after variable expansion.
- Lines 27185-27250 probe for iconv by linking first with current libraries and then with `$LIBICONV`. A link attempt is rejected through `as_fn_error` when `gcc_no_link=yes`.
- Lines 27251-27430 validate that iconv works. Native builds run a C test program that checks known AIX, Solaris, and HP-UX iconv failures; cross builds use `host_os` guesses, pessimistic for AIX and HP-UX and optimistic otherwise. Success defines `HAVE_ICONV`; failure resets `LIBICONV` and `LTLIBICONV` unless libiconv was actually needed and worked.
- Lines 27433-27479 test the POSIX iconv argument signature and define `ICONV_CONST` to either empty or `const`.
- Lines 27483-27495 produce a textual iconv summary for later configure output.
- Lines 27498 onward enter an outer `else` branch whose opening condition is outside this chunk. Comments explain this branch as a cross-target workaround when normal link-based libstdc++ feature probes cannot be used.
- Lines 27514-27523 derive `CANADIAN` from `with_cross_host`, `build_alias`, `build`, and `target`.
- Lines 27530-28856 handle `with_newlib=yes`: select `os/newlib`, define assumed math and stdlib support, individually compile-check long-double declaration availability, conditionally define `HAVE_ICONV` from `<newlib.h>`, define `HAVE_MEMALIGN`, and add RTEMS-specific capability macros and cache overrides.
- Lines 28857-28986 handle `with_picolibc=yes`: select `os/picolibc`, define similar float math and stdlib support, compile-check configurable iconv and TLS macros in `<picolibc.h>`, and define several POSIX-like facilities.
- Lines 28987 onward handle `with_headers != no` through a `case "${host}"`. Visible cases include `arm*-*-symbianelf*` as a no-op, `avr*-*-*` as a block of assumed float math macros, `mips*-sde-elf*`, `*-aix*`, and `*-darwin*`.
- The `mips*-sde-elf*` and `*-aix*` cases run linker feature setup, including GNU ld detection, `--gc-sections`, `-z relro`, and `-O1`, then probe libm and many math declarations/functions.
- The AIX case additionally defines `_GLIBCXX_USE_DEV_RANDOM`, `_GLIBCXX_USE_RANDOM_TR1`, and `HAVE_USELOCALE`, while explicitly noting that AIX TLS ABI support is not enabled here.
- The Darwin case begins at line 35460 and continues through the end of this chunk, avoiding GNU-ld-specific feature checks but running the same C++ declaration and C function availability probes for libm-related APIs.

## State And Data Dependencies

- Cache variables are the primary state guard. Checks use `am_cv_*`, `gl_cv_*`, `glibcxx_cv_*`, and `ac_cv_*` variables to skip repeated work and preserve externally seeded configure results.
- The chunk frequently switches language modes by assigning `ac_ext`, `ac_cpp`, `ac_compile`, `ac_link`, and `ac_compiler_gnu`, then restores C mode after C++ declaration probes. Incorrect restoration would corrupt all following configure tests.
- `CXXFLAGS` and `CFLAGS` are temporarily overwritten for feature probes, usually with `-fno-builtin -D_GNU_SOURCE`, `-g -Werror -ffunction-sections -fdata-sections`, or `-Wl,--gc-sections`, and then restored from saved variables.
- `LIBS` is temporarily extended with `$LIBICONV` or `$libm` for link/function checks and restored after the relevant probe block.
- Linker tests depend on `$LD --version`, `$LD --help`, `$CC`, `grep`, `sed`, and `$AWK`. The version parser converts dotted ld versions to a numeric `glibcxx_gnu_ld_version`.
- Header probes depend on target headers such as `<iconv.h>`, `<math.h>`, `<stdlib.h>`, `<newlib.h>`, `<picolibc.h>`, and conditionally `<ieeefp.h>`.

## Dependencies

- Earlier chunks must initialize libtool/iconv discovery variables such as `rpathdirs`, `ltrpathdirs`, `hardcode_libdir_flag_spec`, `hardcode_libdir_separator`, `acl_final_prefix`, `acl_final_exec_prefix`, `INCICONV`, `LIBICONV`, and `LTLIBICONV`.
- The outer condition that selects the native/probe path versus the hard-coded cross-target path is outside this chunk. This chunk only shows the `else` body and its target-specific handling.
- Later chunks consume the macros and variables written here when generating config headers, Makefiles, target include selections, and subsequent filesystem/POSIX feature decisions.

## Risks

- The cross-target branch intentionally substitutes assumptions for executable tests. That keeps cross builds moving but can misrepresent target library capabilities if newlib, picolibc, AIX, Darwin, RTEMS, or vendor targets diverge from the encoded assumptions.
- Some probes still perform link tests despite being in cross-oriented logic. If `gcc_no_link=yes`, they hard-fail with `Link tests are not allowed after GCC_NO_EXECUTABLES`, so control flow entering these blocks depends on earlier configure state being consistent.
- Repeated temporary mutation of `CFLAGS`, `CXXFLAGS`, `LIBS`, and language variables creates high risk for cascading false positives/negatives if a restore path is skipped.
- The `--gc-sections` check is partly heuristic: GNU ld version thresholds and help-text greps can accept or reject linkers incorrectly, especially wrappers or non-GNU-compatible linkers with GNU-like output.
- Target-specific hard-coded macros such as RTEMS filesystem support, AIX random support, and picolibc TLS/iconv assumptions affect libstdc++ ABI and header behavior beyond configure itself.
- The chunk ends in the middle of a Darwin `hypotl` declaration probe, so the visible range cannot confirm restoration of C mode, completion of the function check, or subsequent cleanup.

## Unresolved Cross-Chunk References

- The first line is inside an already-open loop/conditional from the previous chunk, so the source and meaning of `rpathdirs`, `ltrpathdirs`, and iconv search results must be resolved from chunk 0003.
- The outer `if` whose `else` begins at line 27498 is not visible. The precise condition deciding between native feature probing and the cross-target fallback must be confirmed from the previous chunk.
- The `case "${host}"` that begins in this chunk continues beyond line 37709. The Darwin branch is incomplete here, and later host cases plus final `esac`/branch cleanup are in later chunks.
- Later chunks must confirm whether `LIBS`, `CXXFLAGS`, language mode variables, and per-host state are restored after the incomplete Darwin probe sequence.
