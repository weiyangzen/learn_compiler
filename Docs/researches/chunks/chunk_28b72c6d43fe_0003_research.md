# Chunk Research: chunk_28b72c6d43fe_0003

Source path: `sources/gcc/libgcobol/configure`  
Line range: 17143-20862

## Scope Notes

This chunk is the final tail of the generated `libgcobol` configure script. It starts immediately after the iconv probe body and continues through libgcobol-specific feature checks, final substitution setup, cache writing, Automake conditional validation, full `config.status` generation, `Makefile`/`libgcobol.spec`/`config.h` instantiation machinery, dependency-file command generation, libtool script generation, and the final invocation of `config.status`.

The code is mostly generated Autoconf/Automake/Libtool shell, but the first third contains project-specific configuration policy for whether libgcobol is buildable and which runtime dependencies are exposed through generated headers, Makefiles, and the GCC spec file.

## APIs And Configuration Surface

- `HAVE_MALLOC_H` is emitted after a `malloc.h` header check.
- `SIZEOF_VOID_P` is computed with `ac_fn_cxx_compute_int` and emitted into `confdefs.h`.
- `${srcdir}/configure.tgt` is sourced to set `LIBGCOBOL_SUPPORTED`, then `use_libgcobol` is derived from `LIBGCOBOL_SUPPORTED` and `enable_libgcobol`.
- `BUILD_LIBGCOBOL_TRUE` and `BUILD_LIBGCOBOL_FALSE` are the Automake conditional outputs. They enable libgcobol build/install rules only when the target is supported/enabled and `__int128` is usable.
- `LIBGCOBOL_VERSION=2:0:0` is the libtool soname version substituted into generated build files.
- `extra_ldflags_libgcobol` is set to `-Wl,-U,___cobol_main` on Darwin hosts and empty elsewhere.
- `$ac_header_list` and `$ac_func_list` drive generated checks that define `HAVE_<header>` and `HAVE_<function>` macros. The concrete list values are initialized earlier in the file.
- `HAVE_DECL_PROGRAM_INVOCATION_SHORT_NAME` is defined from a declaration probe using `_GNU_SOURCE` and `<errno.h>` when `HAVE_ERRNO_H` is available.
- `LIBXML2_CPPFLAGS` and `LIBXML2_LIBS` are configured from either defaults (`-I /usr/include/libxml2`, `-lxml2`) or `--with-target-libxml2*` multilib-aware options.
- `HAVE_CLOCK_GETTIME` may be defined and `LIBS` may gain `-lrt` after a targeted `clock_gettime` check.
- `USE_IEC_60559`, `USE_QUADMATH`, and `HAVE_FLOAT128` are emitted based on libc Float128 support, `_Float128` compiler support, `--enable-libquadmath`, and libquadmath fallback policy.
- `LIBQUADSPEC`, `LIBQUADLIB`, `LIBQUADLIB_DEP`, and `LIBQUADINCLUDE` are produced for `libgcobol.spec` and `Makefile` substitution.
- `HAVE_STRUCT_TM_TM_ZONE` is emitted if `struct tm` has `tm_zone`.
- `SPEC_LIBGCOBOL_DEPS="$LIBS"` captures the accumulated link dependencies for the generated `libgcobol.spec`.
- `ac_config_files` is extended with `Makefile libgcobol.spec`; `config.h`, `default-1`, `depfiles`, and `libtool` were registered earlier and are handled in this generated tail.

## Control Flow

The chunk first completes iconv summary selection, then performs final feature checks:

- `malloc.h` is checked and conditionally defined.
- `sizeof(void *)` is computed; failure is fatal when `void *` exists but its size cannot be computed.
- `configure.tgt` is sourced, then a `case` statement turns target support plus `--enable-libgcobol` into `use_libgcobol`.
- `__int128` support is tested by compiling only under `gcc_no_link=yes`, or by linking otherwise. The result gates `BUILD_LIBGCOBOL`.
- `malloc` and `clock_gettime` are searched in libc/extra libraries before other dependency additions alter `LIBS`.
- Project-level substitution state is set: soname version, Darwin-specific undefined-symbol allowance, header/function probes, and program-name declaration support.
- `sinf128` and `cacosf128` are searched in libc/libm. Together with earlier `strtof128` and `strfromf128` probes, these determine `have_iec_60559_libc_support`.
- libxml2 handling runs only when libgcobol is enabled and `__int128` works. It either chooses defaults or parses comma-separated multilib mappings from the `--with-target-libxml2*` options.
- A second `clock_gettime`/`-lrt` check forces `ac_cv_func_clock_gettime=no` first, then adds `-lrt` and `HAVE_CLOCK_GETTIME` only if the explicit library check succeeds.
- libquadmath policy is derived. If disabled and libc Float128 support is sufficient, only `USE_IEC_60559` is defined. Otherwise `_Float128` is tested and either IEC 60559 libc support or libquadmath is selected.
- When libquadmath is selected, the script probes linker `--as-needed` or Solaris `-zignore` support, inspects `$CXX -static-libgcobol -###` output to shape `LQUADMATH` for static-linking specs, and prefers a sibling `../libquadmath/libquadmath.la` when present.
- `struct tm.tm_zone`, multilib argument propagation, GCC base-version mode, `SPEC_LIBGCOBOL_DEPS`, and configured file targets are finalized.

After line 18198 the flow is generic generated Autoconf output:

- Write `confcache`, filtering cache variables containing newlines and atomically updating `$cache_file` when possible.
- Normalize `prefix`, `exec_prefix`, `LIBOBJS`, and `LTLIBOBJS`.
- Validate required Automake conditionals, including `BUILD_LIBGCOBOL`.
- Create `config.status` as an executable shell script with M4sh initialization, option parsing, recheck support, and log setup.
- Embed initial commands and large sets of Libtool variables into `config.status`, with delayed quoting for single-eval and double-eval shell fragments.
- Map config targets: `config.h`, `default-1`, `depfiles`, `libtool`, `Makefile`, and `libgcobol.spec`.
- Build substitution AWK scripts for `CONFIG_FILES` and a `defines.awk` script from `confdefs.h` for `CONFIG_HEADERS`.
- Instantiate files by resolving input paths, computing source/build directory variables, applying substitutions, handling `datarootdir` compatibility warnings, and atomically replacing outputs.
- Generate config headers and timestamp files such as `stamp-h1`.
- Execute `default-1` by sourcing `${multi_basedir}/config-ml.in` only when `Makefile` was rebuilt.
- Execute `depfiles` by scanning generated Automake Makefiles and creating missing dependency include files as `# dummy`.
- Execute `libtool` by writing `${ofile}T`, embedding the base Libtool configuration, splicing in `ltmain.sh`, choosing optimized or portable helper functions based on shell capabilities, installing the finished `$ofile`, and appending a `CXX` tag configuration.
- Exit `config.status`, restore cleanup state, optionally run `config.status`, and finally warn about unrecognized configure options.

## State And Side Effects

- `confdefs.h` is appended throughout this range with C preprocessor definitions consumed later by generated `config.h`.
- `LIBS` is mutated by successful library searches for `malloc`, `clock_gettime`, Float128 math functions, and possibly `-lrt`. This accumulated value feeds both build linking and `SPEC_LIBGCOBOL_DEPS`.
- `LDFLAGS` and `ac_cxx_werror_flag` are temporarily modified during the `--as-needed` probe, then restored.
- Temporary files include `conftest.*`, `conftest.cmd`, `confcache`, `conf$$subs.*`, and a generated `./confXXXXXX` config-status temporary directory.
- `config.status` is generated, chmodded executable, and then invoked unless `no_create=yes`.
- Generated outputs include `Makefile`, `libgcobol.spec`, `config.h`, dependency stub files under Automake dependency directories, and the `libtool` script named by `ofile`.
- The script writes to `config.log`, temporarily redirects fd 5 to `/dev/null` while running `config.status`, then reopens it.
- Shell traps remove temporary config-status directories and unfinished libtool temp files unless debug mode is enabled.

## Dependencies

- Autoconf helper functions and variables defined earlier: `ac_fn_cxx_check_header_mongrel`, `ac_fn_cxx_compute_int`, `ac_fn_cxx_try_compile`, `ac_fn_cxx_try_link`, `ac_fn_cxx_check_header_compile`, `ac_fn_cxx_check_decl`, `ac_fn_cxx_check_func`, `ac_fn_cxx_check_member`, `as_fn_error`, `as_fn_append`, quoting variables, and compiler/linker state.
- Earlier option parsing initializes `enable_libgcobol`, `enable_libquadmath`, `with_target_libxml2`, `with_target_libxml2_include`, `with_target_libxml2_lib`, `multilib`, `with_gcc_major_version_only`, `gcc_no_link`, `host`, `host_os`, `srcdir`, and many tool variables.
- `${srcdir}/configure.tgt` is required for `LIBGCOBOL_SUPPORTED`.
- `$CC` must support `--print-multi-directory` for multilib-aware libxml2 path selection.
- `$CXX` is used for language/link probes and for inspecting `-static-libgcobol -###` behavior.
- `../libquadmath/libquadmath.la` is optionally consumed to prefer an in-tree libquadmath build.
- `Makefile.in`, `libgcobol.spec.in`, `config.h.in`, `${multi_basedir}/config-ml.in`, and `$ac_aux_dir/ltmain.sh` are required by `config.status`.
- External utilities include `sed`, `awk`, `grep`, `sort`, `diff`, `mv`, `cp`, `chmod`, `mkdir`, `mktemp`, `tr`, `expr`, and shell builtins.

## Risks And Edge Cases

- libgcobol is silently disabled when `configure.tgt` does not set support or when `__int128` fails, unless the user explicitly requested `--enable-libgcobol=yes`, in which case the target support part can be overridden but `__int128` still gates `BUILD_LIBGCOBOL`.
- The default libxml2 path uses `LIBXML2_CPPFLAGS="-I /usr/include/libxml2"` with a space after `-I`; consumers must tolerate that spelling.
- libxml2 option parsing depends on exact multilib directory names from `$CC --print-multi-directory`; missing mappings are fatal. The include-option parser also uses a `fallback` variable for unmapped non-keyed include paths, and this variable is not reset inside the loop in this chunk.
- The second `clock_gettime` block resets `ac_cv_func_clock_gettime=no`, so earlier function-probe state is intentionally overridden before the explicit `-lrt` check.
- Float128 selection has several coupled states: libc IEC support, `_Float128` compiler syntax, `__float128`, long-double-as-quad exclusion, user `--enable-libquadmath`, linker as-needed support, and in-tree libquadmath availability. A mismatch can produce incorrect `USE_IEC_60559`/`USE_QUADMATH` definitions or wrong spec-file link behavior.
- The `_Float128` probe rejects targets where `long double` is already IEEE quad, treating libquadmath as unnecessary. Other chunks must show how the runtime handles that case.
- `LQUADMATH` static-link spec construction is based on parsing driver diagnostic output with `grep`; compiler formatting changes could leave it at plain `-lquadmath`.
- Generated `config.status` has the usual Autoconf quoting and path risks. Values with newlines are stripped from cache output, and many substitution variables are shell-evaled after delayed quoting.
- `config.status` replaces output files after generating temp output; failures in filesystem operations or read-only build trees surface late as `could not create` or write-failure errors.
- The dependency-file command creates dummy dependency include files based on generated Makefile syntax. If Automake output changes, the scan can miss files or create stale placeholders.

## Unresolved Cross-Chunk References

- The iconv probe logic begins before line 17143; this chunk only sees the final summary assignment.
- `$ac_header_list`, `$ac_func_list`, `$ac_subst_vars`, `$ac_config_headers`, `$ac_config_commands`, tool variables, option variables, and most Libtool variables are initialized earlier.
- The contents of `configure.tgt` are outside this chunk, so the actual target support matrix for `LIBGCOBOL_SUPPORTED` is not visible here.
- Earlier `strtof128` and `strfromf128` checks feed `have_iec_60559_libc_support`, but their probes are outside the requested range.
- `Makefile.in` and `libgcobol.spec.in` determine how `BUILD_LIBGCOBOL`, `LIBXML2_*`, `LIBQUAD*`, `USE_IEC_60559`, and `SPEC_LIBGCOBOL_DEPS` are consumed.
- The generated `config.h.in` controls which `confdefs.h` macros are materialized into the final header.
- `ltmain.sh` supplies most libtool runtime behavior; this chunk only embeds configuration values and helper functions around it.
- The runtime source files that use `HAVE_FLOAT128`, `USE_QUADMATH`, `USE_IEC_60559`, `HAVE_CLOCK_GETTIME`, and `HAVE_STRUCT_TM_TM_ZONE` are outside this configure-script chunk.
