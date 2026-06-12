# Chunk Research: chunk_f8b1b839de92_0002

Source path: `sources/gcc/libquadmath/configure`  
Line range: 9002-16210

## Scope

This chunk is the second requested slice of the generated GNU Autoconf/libtool `configure` script for the GCC Quad-precision Math Library. It starts inside libtool's platform-specific shared-library linker setup, finishes dynamic linker and hardcode policy detection, configures libtool `dlopen` and stripping support, reports shared/static build decisions, then moves into libquadmath-specific compiler, install-directory, math, locale, symbol-versioning, `__float128`, printf-hook, i18n, and CET probes. The final third writes the cache, validates Automake conditionals, generates `config.status`, and embeds the generated `libtool` script creation logic.

Because this is generated shell, the visible "APIs" are mostly command-line options, cache variables, substitution variables, generated files, and configure-time shell functions rather than application-callable routines.

## APIs And Entry Points

- Script entry point remains the top-level `configure` shell script; this chunk is executed as part of the normal configure control flow begun before line 9002.
- Generated outputs affected in this range include `config.status`, `Makefile`, `config.h`, dependency stamp files, depfiles, and `libtool`.
- Libtool configuration variables finalized here include `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `module_expsym_cmds`, `hardcode_*`, `runpath_var`, `shlibpath_var`, `library_names_spec`, `soname_spec`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`, `enable_dlopen*`, `striplib`, `old_striplib`, `enable_shared`, and `enable_static`.
- User-facing options handled or finalized in this range include `--enable-darwin-at-rpath`, `--enable-maintainer-mode`, `--with-toolexeclibdir`, `--enable-symvers`, `--enable-cet`, `--enable-generated-files-in-srcdir`, and `--with-gcc-major-version-only`.
- Libquadmath feature macros written to `confdefs.h` include `HAVE_MATH_H_SIGNGAM`, `HAVE_SQRTL`, `HAVE_CBRTL`, `HAVE_FEHOLDEXCEPT`, `HAVE_FESETROUND`, `HAVE_FEUPDATEENV`, `HAVE_FESETENV`, `HAVE_FETESTEXCEPT`, `HAVE_STRTOULL`, `HAVE_HIDDEN_VISIBILITY`, `HAVE_PRINTF_HOOKS`, `USE_NL_LANGINFO`, `USE_NL_LANGINFO_WC`, `USE_LOCALECONV`, and `USE_I18N_NUMBER_H`.
- Automake conditional variables set here include `ENABLE_DARWIN_AT_RPATH_*`, `MAINTAINER_MODE_*`, `LIBQUAD_USE_SYMVER_*`, `LIBQUAD_USE_SYMVER_GNU_*`, `LIBQUAD_USE_SYMVER_SUN_*`, `BUILD_LIBQUADMATH_*`, `GENINSRC_*`, `am__EXEEXT_*`, and `am__fastdepCC_*`.

## Control Flow

1. Lines 9002-10026 complete libtool shared-library linker selection. The code branches primarily on `with_gnu_ld`, `host_os`, `host_cpu`, `host_vendor`, compiler basename, and compiler/linker probes. It assigns shared-library creation commands for GNU/Linux, AIX, Darwin, HP-UX, IRIX, Solaris, SysV, Windows-like hosts, and other supported targets, or disables shared library support with `ld_shlibs=no`.
2. Lines 10027-10220 decide whether `-lc` must be explicitly added when building shared libraries. This test compiles a temporary object, invokes the selected `archive_cmds`, greps verbose output for ` -lc `, caches `lt_cv_archive_cmds_need_lc`, and updates `archive_cmds_need_lc`.
3. Lines 10319-11030 compute dynamic linker characteristics. For GCC builds, the script extracts the compiler library search path with `$CC -print-search-dirs`, normalizes multilib directories, deduplicates with `awk`, and then sets host-specific library naming, soname, shlib path, search path, runpath override, and dynamic linker metadata.
4. Lines 11075-11101 convert hardcode capabilities into `hardcode_action` (`relink`, `immediate`, or `unsupported`) and adjust `enable_fast_install` based on relinking, inherited rpath, shared-library path behavior, and whether shared libraries are enabled.
5. Lines 11109-11541 configure libtool `dlopen` support. If `enable_dlopen` is not yes, related support remains unknown; otherwise the script searches for platform APIs (`load_add_on`, `LoadLibrary`, `dlopen`, `dyld`, `shl_load`, `dld_link`) and may compile/run temporary programs to determine whether a program, and then a statically linked program, can `dlopen` itself.
6. Lines 11564-11685 configure library stripping commands and report whether libtool supports shared libraries, whether shared/static libraries will be built, and AIX-specific static/shared namespace behavior.
7. Lines 11687-12457 restore C compiler state, schedule `libtool` generation, set Windows DLL install flags, handle Darwin `@rpath` and maintainer mode conditionals, rediscover/validate `CC`, check GNU C, `-g`, C89 mode, `-c -o`, dependency style, require GCC for libquadmath, and validate the C preprocessor.
8. Lines 12459-12909 calculate `toolexecdir` and `toolexeclibdir`, choose `LIBM`, check public headers, probe `math.h` `signgam`, and, when link tests are permitted, check for math and floating-point environment functions in `-lm`.
9. Lines 12910-13561 finish feature detection for math functions, hidden visibility, GNU/Sun/no symbol versioning, `__float128`, glibc-style printf hook APIs, locale APIs, i18n output digit rewriting, CET flags, and a powerpc64le Linux long-double attribute workaround.
10. Lines 13564-14004 write the cache twice around late substitutions, set `multilib_arg`, handle generated files in source directories, determine GCC version path filtering, register `Makefile`, compute `LIBOBJS`/`LTLIBOBJS`, check generated-file timestamps, and validate all required Automake conditionals.
11. Lines 14005-16210 create `config.status`. The generated script includes M4sh initialization, option parsing, recheck support, config log reopening, init commands, substitution escaping, `CONFIG_FILES`/`CONFIG_HEADERS`/`CONFIG_COMMANDS` dispatch, Makefile/config.h instantiation machinery, depfile creation, multilib support inclusion, and generated `libtool` script emission from `ltmain.sh`.

## State And Data Flow

- `ld_shlibs` and `can_build_shared` are central state gates. If platform probes fail, shared-library construction is disabled and later `enable_shared` is forced to `no`.
- `archive_cmds`, `archive_expsym_cmds`, `whole_archive_flag_spec`, `allow_undefined_flag`, `no_undefined_flag`, `hardcode_libdir_flag_spec`, and related libtool variables are progressively overwritten by host-specific case arms. These values are later quoted into `config.status` and finally emitted into the generated `libtool` script.
- Dynamic linker metadata flows from the `host_os` case into `library_names_spec`, `soname_spec`, `shrext_cmds`, `shlibpath_var`, `shlibpath_overrides_runpath`, `version_type`, `need_lib_prefix`, `need_version`, `hardcode_into_libs`, and system library search path variables.
- The `GCC` flag is first used by libtool, then reset around the libquadmath compiler rediscovery. After the second compiler probe, `GCC` must equal `yes`; otherwise configure hard-fails with `libquadmath must be built with GCC`.
- `confdefs.h` is the accumulating source of generated `config.h` definitions. This chunk appends feature macros based on compile/link probes and later converts `confdefs.h` into an embedded `defines.awk` script inside `config.status`.
- `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, and `LIBS` are repeatedly saved, mutated for probes, and restored. Important temporary mutations include `-Werror`, `-ldl`, `-ldld`, `-lsvld`, `-lm`, `-fPIC -shared -Wl,--version-script`, `-Wl,-M`, and `-fcf-protection`.
- `toolexecdir` and `toolexeclibdir` depend on `version_specific_libs`, `with_cross_host`, `target_alias`, `gcc_version`, `MULTISUBDIR`, `with_toolexeclibdir`, and `$CC -print-multi-os-directory`.
- `XCFLAGS` is extended with `CET_FLAGS` when CET is enabled, and may receive `-mno-gnu-attribute` for qualifying `powerpc64le*-linux*` targets.
- `config.status` receives a large escaped snapshot of configure state, including compiler tools, libtool commands, conditionals, directory variables, multilib arguments, and package metadata.

## Dependencies

- Shell tools used heavily in this range include `sed`, `awk`, `grep`, `egrep`, `sort`, `diff`, `expr`, `tr`, `mkdir`, `rm`, `mv`, `cp`, `chmod`, `hostname`/`uname`, `dump`, `strings`, `printf`, and `cat`.
- Toolchain dependencies include `$CC`, `$CPP`, `$LD`, `$NM`, `$AR`, `$STRIP`, `$RANLIB`, `$OBJDUMP`, and platform tools such as Darwin `dsymutil`/`nmedit`/`lipo`/`otool`, AIX `dump`, OS/2 `emxexp`/`emximp`, and Amiga `a2ixlibrary`.
- Generated or auxiliary files referenced include `confdefs.h`, `conftest.*`, `conftest.map`, `confcache`, `config.log`, `$cache_file`, `Makefile.in`, `config.h.in`, `depcomp`, `${multi_basedir}/config-ml.in`, and `$ac_aux_dir/ltmain.sh`.
- Header and library probes depend on platform C library headers/functions: `fenv.h`, `langinfo.h`, `locale.h`, `wchar.h`, `wctype.h`, `limits.h`, `ctype.h`, `printf.h`, `errno.h`, `math.h`, `sqrtl`, `cbrtl`, `fe*` functions, `strtoull`, `dlopen`/`dlsym`, and locale/i18n GNU extensions.
- Target behavior depends on previously computed variables from earlier chunks: `host`, `host_os`, `host_cpu`, `host_vendor`, `target`, `target_os`, `build`, `cross_compiling`, `gcc_no_link`, `enable_shared`, `enable_static`, `enable_fast_install`, `pic_mode`, `lt_prog_compiler_*`, `_lt_dar_*`, `supports_anon_versioning`, `ac_subst_vars`, and many `ac_cv_*`/`lt_cv_*` cache variables.

## Risks And Edge Cases

- The range starts in the middle of a `case` branch from the prior chunk, so the opening context for libtool PIC/linker setup is not visible here. Interpreting line 9002 as a standalone shell fragment would be invalid.
- This file is generated from Autoconf, Automake, and libtool inputs. Direct edits are brittle because regeneration can overwrite them and because many shell fragments are double-quoted for delayed evaluation in generated `libtool`.
- Many platform branches are old or specialized. Small quoting changes can break hosts whose linkers require exact flag ordering, such as AIX, HP-UX, Darwin, Solaris, Windows-like targets, and SysV variants.
- Link tests are guarded by `gcc_no_link`; attempting a link after `GCC_NO_EXECUTABLES` is treated as a configure error. Cross builds therefore depend heavily on cache values and compile-only fallbacks.
- `archive_cmds_need_lc` executes the computed `archive_cmds` as part of detection. If a platform-specific command has side effects or assumes directories/files not set up by the probe, the cached result can be misleading.
- Dynamic linker search path extraction parses compiler and `/etc/ld.so.conf` output with shell, sed, awk, and glob includes. Unusual path syntax or unreadable include targets can affect `sys_lib_*_path_spec`.
- The `dlopen_self` tests run generated executables when not cross-compiling. Sandboxed, hardened, or restricted environments may report false negatives even when the target runtime supports the feature.
- `__float128` detection deliberately rejects LoongArch and has PowerPC complex-mode differences. A positive result controls `BUILD_LIBQUADMATH`; incorrect cache values can build or skip the library incorrectly.
- Symbol versioning detection distinguishes GNU and Sun linker map-file syntax. The Sun fallback uses `target_os`, while much of surrounding libtool logic keys on `host_os`; mismatches matter for Canadian/cross configurations.
- CET `--enable-cet=yes` hard-fails if the assembler lacks `setssbsy`; `auto` silently disables CET if the compile probe fails. It only considers i386/x86_64 Linux host triples.
- `config.status` generation performs extensive quoting and delimiter selection. Values containing newlines are stripped from cache variables, but unusual shell metacharacters in paths, compiler commands, or substitution variables still remain high-risk.
- The chunk writes and executes files (`confcache`, `config.status`, generated `libtool`, depfiles, `config.h`, `Makefile`) as normal configure behavior. These are build artifacts, not source edits.

## Unresolved Cross-Chunk References

- The libtool compiler/PIC setup case begins before line 9002; variables such as `lt_prog_compiler_pic`, `lt_prog_compiler_wl`, `supports_anon_versioning`, `_lt_dar_allow_undefined`, and `with_gnu_ld` are initialized earlier.
- The full option parser, package metadata setup, initial cache loading, `ac_subst_vars`, `ac_config_headers`, and many helper functions are defined before this chunk.
- `config.status` continues to depend on templates and command tags declared before this range, especially `config.h`, `default-1`, `depfiles`, `libtool`, and `Makefile`.
- The generated `libtool` script body is copied from `$ac_aux_dir/ltmain.sh`, which is outside this chunk and not embedded here except for insertion points.
- The Makefile and config header templates that consume `LIBQUAD_USE_SYMVER_*`, `BUILD_LIBQUADMATH_*`, `GENINSRC_*`, `toolexeclibdir`, `LIBM`, `XCFLAGS`, and the feature macros are outside this line range.
- Tests or runtime code that consume detected macros such as `HAVE_PRINTF_HOOKS`, `USE_NL_LANGINFO`, `HAVE_HIDDEN_VISIBILITY`, and `HAVE_*` math functions are not visible in this configure-script chunk.
