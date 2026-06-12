# Chunk Research: chunk_043918ee57dc_0004

Source path: `sources/gcc/libgfortran/configure`
Line range: 29683-35759

## Scope

This chunk covers the final part of the generated `libgfortran` `configure` script. It begins in the middle of the `_Float128` math-library probing block, continues through target/runtime capability checks, computes libquadmath and IEEE-60559 configuration state, then writes and runs the generated `config.status` script. The chunk ends at configure completion and final warning emission for unrecognized options.

## APIs and Feature Probes

The opening section is a sequence of Autoconf link probes for `_Float128` and complex `_Float128` math entry points. Each probe uses the same API pattern:

- Check an Autoconf cache variable named `gcc_cv_math_func_<name>`.
- Reject link tests if `gcc_no_link=yes`.
- Generate `conftest.$ac_ext` with conditional includes for `complex.h` and `math.h`.
- Force a symbol reference through `int (*ptr)() = (int (*)())<name>;`.
- Run `ac_fn_c_try_link`.
- Define `HAVE_<UPPERCASE_NAME>` in `confdefs.h` on success.

The line range starts after the beginning of the `powf128` probe, so the chunk only contains the tail of that check and the `HAVE_POWF128` definition path. It then fully covers probes for:

- `cpowf128`, `roundf128`, `lroundf128`, `llroundf128`, `scalbnf128`
- `sinf128`, `csinf128`, `sinhf128`, `csinhf128`
- `sqrtf128`, `csqrtf128`, `tanf128`, `ctanf128`, `tanhf128`, `ctanhf128`
- `truncf128`, `erff128`, `erfcf128`
- Bessel-family functions `j0f128`, `j1f128`, `jnf128`, `y0f128`, `y1f128`, `ynf128`
- Gamma functions `tgammaf128`, `lgammaf128`
- Inverse complex functions `cacosf128`, `cacoshf128`, `casinf128`, `casinhf128`, `catanf128`, `catanhf128`

After the math probes, this chunk checks filesystem and target runtime behavior:

- Reliable `stat`: native execution creates `foo` and `bar`, compares `st_dev` and `st_ino`, and defines `HAVE_WORKING_STAT` when distinct files produce distinct identities. Cross builds assume unreliable `stat` on MinGW and reliable elsewhere.
- `__mingw_snprintf`: link probe against an explicit `extern int __mingw_snprintf(char *, size_t, const char *, ...);`, defining `HAVE_MINGW_SNPRINTF` when present.
- GNU libc `feenableexcept` in `-lm`: temporary `LIBS="-lm $LIBS"` link probe defines `HAVE_FEENABLEEXCEPT`.
- `clock_gettime` in `-lrt`: only runs when `ac_cv_func_clock_gettime=no`; it defines `HAVE_CLOCK_GETTIME_LIBRT` but intentionally does not permanently add `-lrt`, because libgfortran can use a weak reference.
- SysV/Solaris floating-point exception APIs: probes `fpsetmask`, types `fp_except`, `fp_except_t`, `fp_rnd`, `fp_rnd_t`, functions `fpsetsticky`, `fpresetsticky`, AIX functions `fp_trap` and `fp_enable`.
- `_SOFT_FLOAT`: compile probe sets shell state `have_soft_float=yes` if the preprocessor symbol exists.
- POSIX `getpwuid_r`: only if `ac_cv_func_getpwuid_r=yes`, link-checks the five-argument POSIX signature and defines `HAVE_POSIX_GETPWUID_R`.
- Compiler/linker attributes and builtins: probes hidden visibility, `__attribute__((alias))`, `__atomic_fetch_add`/`__atomic_add_fetch`, `#pragma weak`, and weakref.
- Target file semantics: can unlink an open file, and whether native text writes produce CRLF when read with `O_BINARY`. Cross builds special-case MinGW.
- x86 code-generation feature flags: compile probes for `-mavx`, `-mavx2`, `-mavx512f`, `-mfma -mno-fma4`, `-mfma4 -mno-fma`, and `-mavx -mprefer-avx128`, defining `HAVE_AVX`, `HAVE_AVX2`, `HAVE_AVX512F`, `HAVE_FMA3`, `HAVE_FMA4`, and `HAVE_AVX128` as applicable.

## Libquadmath and `_Float128` Control Flow

The chunk synthesizes `have_iec_60559_libc_support` from earlier and current probes. It requires both string conversion support from earlier chunks (`ac_cv_func_strtof128=yes` and `ac_cv_func_strfromf128=yes`) and representative math coverage from this chunk (`gcc_cv_math_func_sinf128=yes` and `gcc_cv_math_func_cacosf128=yes`).

`--enable-libquadmath-support` is normalized through `ENABLE_LIBQUADMATH_SUPPORT` and `enable_libquadmath_support`:

- If the user sets it to `no`, `_Float128` support via libquadmath is disabled.
- If the user sets or defaults it to `default`, libgfortran may prefer libc IEC-60559 support when available.
- If not specified and libc does not provide the required IEC-60559 surface, the default is to use libquadmath.

The `_Float128` usability check is gated by `enable_libquadmath_support != no`. It initializes `LIBQUADSPEC`, `LIBQUADLIB`, `LIBQUADLIB_DEP`, `LIBQUADINCLUDE`, and `USE_IEC_60559`. The conftest rejects LoongArch with a preprocessor error, exercises `_Float128`, `_Complex _Float128`, `__float128`, `__builtin_huge_valf128`, and both `F128` and `Q` literals. If `gcc_no_link=yes`, this falls back to a compile-only probe; otherwise it uses a link probe.

When `_Float128` is usable:

- `HAVE_FLOAT128` is always defined.
- `USE_IEC_60559` is defined only when libc support is complete, libquadmath support mode is `default`, and `_Float128` is usable.
- The script probes linker support for Solaris-style `-zignore/-zrecord`, then GNU-style `--as-needed/--no-as-needed`.
- It inspects `$FC -static-libgfortran -###` output to determine how static libgfortran is expressed and builds a matching `LQUADMATH` spec for `-Bstatic/-Bdynamic`, `-bstatic/-bdynamic`, `-aarchive_shared/-adefault`, or direct `libquadmath.a%s`.
- `LIBQUADSPEC` wraps `LQUADMATH` in as-needed flags where possible.
- If not using libc IEC-60559 support, it prefers an in-tree `../libquadmath/libquadmath.la` and include path, otherwise falls back to `-lquadmath`.

If `_Float128` is not usable, `USE_IEC_60559` is reset to `no`.

## Host Configuration and Makefile State

The chunk sources `${srcdir}/configure.host`, then reports and propagates host-dependent FPU state:

- `fpu_host` becomes `FPU_HOST_HEADER=config/${fpu_host}.h`.
- `ieee_support` drives Automake conditionals `IEEE_SUPPORT_TRUE` and `IEEE_SUPPORT_FALSE`.
- `ieee_flags` becomes `IEEE_FLAGS`.
- `tmake_file` is filtered to existing files under `${srcdir}/config` and rewritten as Makefile-relative `$(srcdir)/config/<file>` references.

This section relies on shell variables assigned by `configure.host`, not defined in this chunk. Those values control whether IEEE modules are built and which target-specific FPU header and make fragments the generated build uses.

The chunk also handles `--with-gcc-major-version-only`. If enabled, `get_gcc_base_ver` becomes a `sed` command that strips the GCC version to the major component; otherwise it is `cat`.

## Generated `config.status`

The final third of the chunk is generated Autoconf machinery. It performs these steps:

- Writes the cache twice: once before adding output files and again after setting `ac_config_files="$ac_config_files Makefile libgfortran.spec"`.
- Normalizes `prefix`, `exec_prefix`, `DEFS`, `LIBOBJS`, and `LTLIBOBJS`.
- Verifies Automake conditionals are defined: `MAINTAINER_MODE`, `AMDEP`, `am__fastdepCC`, `HAVE_REAL_17`, symbol-versioning conditionals, `LIBGFOR_MINIMAL`, `HAVE_HWCAP`, `ENABLE_DARWIN_AT_RPATH`, `ENABLE_CAF_SHMEM`, `IEEE_SUPPORT`, and `HAVE_AVX128`.
- Creates `./config.status`, writes M4sh initialization helpers, and appends command-line parsing for `--help`, `--version`, `--config`, `--debug`, `--recheck`, `--file`, `--header`, quiet mode, and explicit target tags.
- Embeds initialization commands carrying build and tool variables such as `srcdir`, `host`, `target`, `with_multisubdir`, `CONFIG_SHELL`, `CC`, `CXX`, `GFORTRAN`, `GDC`, and dependency-tracking state.
- Emits libtool variable quoting setup for the default C tag and the `FC` tag.
- Defines config targets for `config.h`, `default-1`, `depfiles`, `libtool`, `gstdint.h`, `Makefile`, and `libgfortran.spec`.
- Generates substitution machinery for `CONFIG_FILES`, including `subs.awk`, `VPATH` neutralization for in-tree builds, datarootdir compatibility warnings, and file creation.
- Generates header machinery from `confdefs.h` into `defines.awk`, then creates `config.h` and timestamp files.
- Executes command targets:
  - `default-1`: runs top-level multilib support from `${multi_basedir}/config-ml.in` when `Makefile` is generated.
  - `depfiles`: creates missing Automake dependency include files.
  - `libtool`: writes the libtool script from configured libtool variables and `ltmain.sh`, including the `FC` tag configuration.
  - `gstdint.h`: emits a generated fallback/stdint compatibility header based on cached type/header results.
- Exits `config.status` successfully, then the outer `configure` invokes it unless `no_create=yes`.
- Restores logging and emits warnings for unrecognized options when option checking is enabled.

## State Mutated

Primary `confdefs.h` macros defined in this chunk include the `HAVE_*F128` math macros, `HAVE_WORKING_STAT`, `HAVE_MINGW_SNPRINTF`, `USE_IEC_60559`, `HAVE_FLOAT128`, `HAVE_FEENABLEEXCEPT`, `HAVE_CLOCK_GETTIME_LIBRT`, floating-point API/type macros, `HAVE_POSIX_GETPWUID_R`, visibility/alias/atomic/weak support macros, file semantic macros, CRLF and SIMD/FMA macros.

Important shell/cache variables set or consumed include:

- `gcc_cv_math_func_*` for `_Float128` math functions
- `libgfor_cv_have_working_stat`, `libgfor_cv_have_mingw_snprintf`, `libgfor_cv_have_float128`, `libgfor_cv_have_as_needed`
- `have_iec_60559_libc_support`, `ENABLE_LIBQUADMATH_SUPPORT`, `enable_libquadmath_support`, `USE_IEC_60559`
- `LIBQUADSPEC`, `LIBQUADLIB`, `LIBQUADLIB_DEP`, `LIBQUADINCLUDE`, `LQUADMATH`
- `have_feenableexcept`, `have_fpsetmask`, `have_fpsetsticky`, `have_fpresetsticky`, `have_fp_trap`, `have_fp_enable`, `have_soft_float`
- `FPU_HOST_HEADER`, `IEEE_SUPPORT_TRUE`, `IEEE_SUPPORT_FALSE`, `IEEE_FLAGS`, `tmake_file`
- `HAVE_AVX128_TRUE`, `HAVE_AVX128_FALSE`
- `ac_config_files`, `CONFIG_STATUS`, `CONFIG_FILES`, `CONFIG_HEADERS`, `CONFIG_COMMANDS`

Temporary files and generated artifacts include `conftest.*`, `foo`, `bar`, `testfile`, `conftest.cmd`, `confcache`, `config.status`, `Makefile`, `libgfortran.spec`, `config.h`, `libtool`, and `gstdint.h`. Most `conftest.*` artifacts are removed immediately; output artifacts are created through `config.status`.

## Dependencies

This chunk depends heavily on earlier configure initialization:

- Autoconf helpers such as `ac_fn_c_try_link`, `ac_fn_c_try_compile`, `ac_fn_c_try_run`, `ac_fn_c_check_type`, `ac_fn_c_check_func`, `as_fn_error`, and `as_fn_append`.
- Tool variables such as `CC`, `FC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `SHELL`, `AWK`, `SED`, `GREP`, `EGREP`, `FGREP`, `RM`, `MKDIR_P`, `INSTALL`, `ECHO`, and libtool substitution variables.
- Cache variables from earlier chunks, especially `ac_cv_func_strtof128`, `ac_cv_func_strfromf128`, `ac_cv_func_clock_gettime`, `ac_cv_func_getpwuid_r`, integer type/header cache variables used by `gstdint.h`, and Automake/libtool conditionals checked before `config.status` generation.
- Source-tree files `${srcdir}/configure.host`, `${srcdir}/config/<tmake_file>`, `${multi_basedir}/config-ml.in`, `$ac_aux_dir/ltmain.sh`, and templates for `Makefile`, `libgfortran.spec`, and `config.h`.
- Target headers and libraries: `math.h`, `complex.h`, `stdio.h`, `sys/types.h`, `sys/stat.h`, `unistd.h`, `floatingpoint.h`, `ieeefp.h`, `pwd.h`, `fcntl.h`, `errno.h`, `stdlib.h`, `-lm`, `-lrt`, and optionally in-tree or system libquadmath.

## Risks and Edge Cases

The math-function probes only prove that a symbol can be linked, not that its prototype, ABI, exception behavior, rounding behavior, or IEC-60559 semantics are correct. The forced `int (*)()` cast is intentionally permissive and can hide prototype mismatches.

`have_iec_60559_libc_support` uses a small sentinel set: string conversion functions from earlier chunks plus `sinf128` and `cacosf128`. A libc could pass those probes while missing other `_Float128` functions checked here, or could expose symbols with incomplete semantics.

Several target-behavior probes execute test programs. Cross builds use hard-coded target heuristics, notably MinGW special cases for `stat`, unlinking open files, and CRLF. Those defaults may be wrong for unusual runtimes or compatibility layers.

The `_Float128` usability probe has target-specific policy embedded in generated code: LoongArch is rejected even if the compiler accepts `__float128`. Any change to LoongArch `_Float128` policy must be coordinated with the m4/source configure logic, not just this generated file.

The libquadmath spec inference parses `$FC -static-libgfortran -###` output with `grep` patterns. Driver-output format changes or localized diagnostics could select the generic `-lquadmath` path and lose static-link behavior.

The `--as-needed` probe temporarily forces `ac_c_werror_flag=yes` and mutates `LDFLAGS`; restoration appears local and explicit, but failures in surrounding generated shell code could leave diagnostic state misleading in `config.log`.

The SIMD/FMA checks are compile-only and use target flags directly in `CFLAGS`. They test compiler acceptance and builtin lowering, not whether the configured runtime should dispatch to those instructions safely on all target CPUs.

The generated `config.status` section writes executable shell scripts and generated headers through extensive quoting and substitution logic. Most behavior is standard Autoconf/Libtool machinery, but it is sensitive to newlines in cache variables, unusual file names, non-POSIX shell behavior, and missing templates.

## Unresolved Cross-Chunk References

The line range starts inside the `powf128` check. The beginning of that probe, including the initial `checking for powf128` emission and cache guard, is in the previous chunk.

The `_Float128` and libquadmath decision relies on `ac_cv_func_strtof128`, `ac_cv_func_strfromf128`, and likely earlier `_Float128` function probes not visible here. The broader list of math functions and the macro generation source should be checked in the preceding configure/configure.ac chunks.

Many conditionals verified near `config.status` generation are defined earlier: `MAINTAINER_MODE`, `AMDEP`, `am__fastdepCC`, `HAVE_REAL_17`, symbol-versioning conditionals, `LIBGFOR_MINIMAL`, `HAVE_HWCAP`, `ENABLE_DARWIN_AT_RPATH`, and `ENABLE_CAF_SHMEM`. This chunk only validates their existence.

`configure.host` is sourced in this chunk, but its contents are outside this source range. The meanings of `fpu_host`, `ieee_support`, `ieee_flags`, and `tmake_file` require that file.

The `config.status` output depends on substitution lists and templates prepared earlier in configure. This chunk writes the machinery and invokes it, but most substitution variable values originate before line 29683.
