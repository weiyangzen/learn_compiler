# Chunk Research: chunk_62ccfb827d0c_0003

Source path: `sources/gcc/libgfortran/configure`
Line range: 17460-29682

## Scope

This chunk is a generated Autoconf shell-script segment for libgfortran configuration. It begins inside the tail of the `sizeof(char)` probe, then completes fixed-width integer compatibility setup, config-header feature checks, pthread and CAF shared-memory detection, `strerror_r` signature checks, and a large generated sequence of math-library symbol probes.

The requested range ends inside the `powf128` probe, so the final test in this chunk is syntactically incomplete and continues in the next chunk.

## APIs And Outputs

- Writes config macros to `confdefs.h`, including `SIZEOF_CHAR`, `HAVE_STRUCT_STAT_ST_BLKSIZE`, `HAVE_STRUCT_STAT_ST_BLOCKS`, `HAVE_STRUCT_STAT_ST_RDEV`, pthread-related macros, `HAVE_STRERROR_R`, `HAVE_STRERROR_R_2ARGS`, `HAVE_LIBM`, hundreds of `HAVE_*` math-function macros, `HAVE_REAL_17`, Power `HAVE___*IEEE128` macros, inline builtin fallback macros, and visible `_Float128`/`f128` math macros through `HAVE_NEXTAFTERF128`.
- Registers `gstdint.h` in `ac_config_commands`, after deriving fallback integer typedef choices for generated stdint support.
- Mutates configure substitution variables such as `PTHREAD_CFLAGS`, `PTHREAD_LIBS`, `PTHREAD_CC`, `CAF_SHMEM_CFLAGS`, `CAF_SHMEM_LIBS`, `ENABLE_CAF_SHMEM_TRUE`, and `ENABLE_CAF_SHMEM_FALSE`.
- Adds `-lm` to `LIBS` when `sin` is found in `libm`.
- Uses Autoconf cache variables heavily: `ac_cv_*`, `ax_cv_PTHREAD_*`, and `gcc_cv_math_func_*`.

## Control Flow

- Lines 17460-17535 finish the `sizeof(char)` result path, define `SIZEOF_CHAR`, and derive fallback type names for `int8_t`, `int16_t`, `int32_t`, optional `int64_t`, and `intptr_t` from earlier `ac_cv_sizeof_*` results.
- Lines 17539-17568 test selected `struct stat` members and emit corresponding `HAVE_STRUCT_STAT_*` macros.
- Lines 17571-17747 special-case newlib cross builds for `mips*` and `nvptx*`. When `hardwire_newlib=1`, the script assumes several libc functions exist and defines them directly; otherwise it iterates over `ac_func_list` with `ac_fn_c_check_func`.
- Lines 17753-18466 run AX_PTHREAD-style detection. The script first honors user-provided `PTHREAD_CFLAGS`/`PTHREAD_LIBS`, then tries platform-specific pthread flags and libraries, handles Clang `-pthread` warning behavior, checks joinable pthread attributes, Solaris special flags, `PTHREAD_PRIO_INHERIT`, and AIX `_r` compiler variants. A successful pthread probe enables `caf_shmem`.
- Lines 18421-18460 add an extra CAF shared-memory compile check for process-shared pthread mutex and condition-variable attributes. Failure disables `enable_caf_shmem`.
- Lines 18468-18511 compile-test two `strerror_r` forms, defining either the 3-argument or 2-argument availability macros if accepted with implicit declarations treated as errors.
- Lines 18513-26244 check `sin` in `-lm`, then perform repetitive C99 and IEEE math symbol probes. Each visible probe links a conftest that includes `<complex.h>` and `<math.h>` when available, assigns the target function to a function pointer, caches the result, and emits `HAVE_<FUNC>` if successful.
- Lines 26246-27110 add the `GFORTRAN_C99_1.1` complex inverse function probes: `cacos*`, `casin*`, and `catan*` variants.
- Lines 27111-28045 run only when `have_real_17=yes`; they define `HAVE_REAL_17` and probe Power/glibc-style `_Float128` symbols named `__acoshieee128`, `__acosieee128`, `__asinhieee128`, `__asinieee128`, `__atan2ieee128`, `__atanhieee128`, `__atanieee128`, `__coshieee128`, `__cosieee128`, `__erfieee128`, `__expieee128`, `__fabsieee128`, `__jnieee128`, `__log10ieee128`, `__logieee128`, `__powieee128`, `__sinhieee128`, `__sinieee128`, `__sqrtieee128`, `__tanhieee128`, `__tanieee128`, and `__ynieee128`.
- Lines 28047-28089 perform an AIX-specific fallback check for `__clog` in `-lm`, defining `HAVE_CLOG` if present.
- Lines 28094-28272 check inline GCC builtins only when normal functions are missing: `__builtin_copysign`, `__builtin_copysignl`, `__builtin_fabs`, and `__builtin_fabsl`.
- Lines 28278-29682 start `_Float128`/libquadmath-style `f128` function probes, from `acosf128` through an incomplete `powf128` test.

## State And Data Effects

- This chunk is configure-time shell code; it does not define runtime libgfortran functions directly.
- Its persistent effects are generated config macros, substituted Makefile variables, and updated configure cache state.
- `LIBS` is restored around most temporary link checks but intentionally retains `-lm` after `HAVE_LIBM` succeeds.
- `CFLAGS`, `LIBS`, `CC`, `ac_link`, and related compiler variables are repeatedly saved, modified for a probe, and restored. The pthread and Clang warning checks are especially stateful because they temporarily alter both `CFLAGS` and the link command.
- `enable_caf_shmem` is derived in two phases: baseline pthread availability first, then process-shared pthread API usability.

## Dependencies

- Relies on Autoconf helper functions and variables defined earlier: `ac_fn_c_try_link`, `ac_fn_c_try_compile`, `ac_fn_c_check_func`, `ac_fn_c_check_member`, `as_fn_error`, `as_fn_executable_p`, `$as_echo`, `$as_tr_cpp`, `$as_tr_sh`, and compiler command templates.
- Depends on earlier probes for `ac_cv_sizeof_char`, `ac_cv_sizeof_int`, `ac_cv_sizeof_short`, `ac_cv_sizeof_long`, `ac_cv_sizeof_void_p`, `ac_cv_type_uint64_t`, `ac_cv_type_u_int64_t`, `ac_cv_type_uintptr_t`, and related stdint/header decisions.
- Depends on externally supplied or earlier configure variables including `host`, `host_os`, `with_newlib`, `GCC`, `CC`, `CPP`, `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `PTHREAD_CFLAGS`, `PTHREAD_LIBS`, `PTHREAD_CC`, `ac_func_list`, `long_double_math_on_this_cpu`, `have_real_17`, and `gcc_no_link`.
- Uses system headers and libraries visible to the configure compiler: `<pthread.h>`, `<string.h>`, `<locale.h>`, `<complex.h>`, `<math.h>`, `libm`, and platform pthread libraries or compiler flags.
- The emitted macros are consumed later by generated `config.h`, `gstdint.h`, libgfortran source conditionals, and Makefile conditionals.

## Risks And Invariants

- This generated script performs many link tests; any path with `gcc_no_link=yes` will error if it reaches link-only probes. Cross builds rely on the newlib hardwire path or cache pre-seeding to avoid impossible executable/link checks.
- The newlib shortcut assumes libc functions are available and may overstate capabilities on nonstandard newlib targets. It also conditionally assumes `strtold` only when long-double math is expected.
- Pthread detection is order-sensitive. The candidate flags are deliberately arranged to avoid known broken libraries and platform quirks; changing the order can select a subtly wrong pthread implementation.
- CAF shared-memory support requires more than pthread linkage. It is disabled unless process-shared mutex and condition attributes compile with the selected pthread flags.
- The math checks verify symbol linkability, not semantic correctness. A platform may provide weak, stubbed, non-IEEE, or differently rounded implementations that still satisfy these probes.
- The function-pointer cast pattern avoids type-specific prototypes but can hide signature mismatches. It is standard for this generated configure style, but it is not a precise API conformance test.
- The Power `__*ieee128` checks declare each function with a single `_Float128` argument, even for names such as `__atan2ieee128` and `__powieee128` that normally suggest two-argument math. This chunk only reports the visible generated test shape; whether companion logic compensates is outside this range.
- The requested line range cuts the `powf128` conftest immediately after the visible includes, so that probe cannot be evaluated from this chunk alone.

## Unresolved Cross-Chunk References

- The beginning of the `sizeof(char)` probe and earlier stdint/header decisions are before this chunk.
- The full `ac_func_list` contents are defined before this range.
- Consumers of `ENABLE_CAF_SHMEM_*`, `CAF_SHMEM_CFLAGS`, and `CAF_SHMEM_LIBS` are in generated Makefile/config output outside this chunk.
- The `powf128` probe body, result handling, and subsequent `_Float128` math probes continue after line 29682.
- The final config generation that turns `confdefs.h` and substitutions into output files is later in `configure`.
