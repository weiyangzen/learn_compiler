# Chunk Research: chunk_bc1f98c7d574_0001

Source: `sources/gcc/libvtv/configure`  
Line range: 1-9083

## Scope

This chunk is the first 9083 lines of a generated GNU Autoconf 2.69 `configure` script for the GNU Vtable Verification Runtime Library (`libvtv`) version 1.0. It covers the M4sh portability prologue, command-line option parsing, help/version output, cache and `config.log` setup, reusable C/C++ probe functions, canonical build/host/target discovery, libvtv feature gating, Automake setup, compiler/tool detection, and the early libtool platform/tool checks. The chunk ends exactly at the start of a Darwin libtool probe for `-single_module`.

## APIs And Entry Points

- Script entry point: executable Bourne shell script invoked as `configure [OPTION]... [VAR=VALUE]...`.
- Public options parsed or advertised in this chunk include standard Autoconf installation/system options plus package/build options such as `--enable-multilib`, `--enable-version-specific-runtime-libs`, `--enable-vtable-verify`, `--enable-dependency-tracking`, `--enable-silent-rules`, `--enable-maintainer-mode`, `--with-toolexeclibdir`, `--enable-shared`, `--enable-static`, `--with-pic`, `--enable-fast-install`, `--with-gnu-ld`, `--disable-libtool-lock`, `--enable-darwin-at-rpath`, `--enable-cet`, and `--with-gcc-major-version-only`.
- Environment-variable API includes precious variables `build_alias`, `host_alias`, `target_alias`, `CC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, `CPP`, and `CXXCPP`, plus user overrides for tools such as `CXX`, `STRIP`, `MKDIR_P`, `AWK`, `AS`, `AR`, `RANLIB`, `LD`, `NM`, `DUMPBIN`, `OBJDUMP`, `LLVM_CONFIG`, and Darwin tools.
- Reusable shell functions defined here:
  - M4sh helpers: `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error`.
  - Autoconf C/C++ probes: `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_try_run`, `ac_fn_c_check_header_compile`, `ac_fn_c_try_link`, `ac_fn_c_check_func`, `ac_fn_cxx_try_compile`, `ac_fn_cxx_try_cpp`, and `ac_fn_cxx_try_link`.
  - Libtool echo helper: `func_echo_all`; larger generated libtool helper bodies appear after this chunk.
- Output contract prepared by this range includes `config.log`, `confdefs.h`, eventual `config.status` substitutions from `ac_subst_vars`, Automake conditional variables such as `ENABLE_VTABLE_VERIFY_TRUE/FALSE`, `AMDEP_*`, `MAINTAINER_MODE_*`, `am__fastdepCC_*`, `am__fastdepCXX_*`, and early libtool variables including `LD`, `NM`, `OBJDUMP`, `AR`, `RANLIB`, `STRIP`, `deplibs_check_method`, and `need_locks`.

## Control Flow

1. Lines 1-564 initialize portable shell behavior. The script normalizes zsh/Bourne behavior, chooses a safe echo implementation, determines `PATH_SEPARATOR`, finds its own path, sanitizes environment variables, may re-exec under `CONFIG_SHELL`, and defines the core M4sh utility functions.
2. Lines 565-867 initialize package metadata, default directories, accepted user options, precious variables, substitution variables, `ac_unique_file=vtv_rts.h`, and `ac_includes_default`.
3. Lines 869-1560 parse command-line options, validate absolute directory arguments, infer early `cross_compiling` from `--host`/`--build`, locate `srcdir`, save precious-variable cache state, print `--help`/`--version`, and optionally recurse into subdirectory help.
4. Lines 1561-2045 define C and C++ compile/preprocess/link/run/header/function probe helpers. These functions write `conftest.*` files, log commands to file descriptor 5, honor warning-as-error flags, and clean temporary objects.
5. Lines 2046-2376 create `config.log`, record platform and `PATH` diagnostics, reconstruct command-line arguments for later `config.status`, install exit/signal traps, create `confdefs.h`, load `CONFIG_SITE`/`config.site`, load or create the cache file, and reject changed precious variables from a previous cached run.
6. Lines 2378-2426 enter the main body, set C compile/link command templates, default `--enable-multilib` to yes, compute `multi_basedir`, mark multilib subdir builds as possibly cross-compiling, and register the `default-1` config command.
7. Lines 2430-2622 parse `--enable-version-specific-runtime-libs`, find auxiliary scripts (`install-sh`, `config.guess`, `config.sub`, `configure`), canonicalize build/host/target triplets, derive noncanonical aliases, and set raw libstdc++ include/link flags for libvtv's C++ runtime dependencies.
8. Lines 2624-3604 locate and validate the C compiler and preprocessor. This includes prefixed/unprefixed compiler search, executable/object suffix checks, run-vs-cross-compile detection, GNU C detection, `-g` and C89 checks, Automake `-c -o` handling, and CPP sanity checks.
9. Lines 3610-3928 find `grep`/`egrep`, test ANSI and common system headers, handle Minix and extension macros, and emit `STDC_HEADERS`, `HAVE_*`, `_GNU_SOURCE`, `_ALL_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, and related feature defines into `confdefs.h`.
10. Lines 3932-4010 implement libvtv-specific feature gating. `--enable-vtable-verify` defaults to no; `${srcdir}/configure.tgt` is sourced to set target support state; Solaris additionally probes constructor init-priority support before setting `use_vtable_verify` and the Automake conditionals.
11. Lines 4012-4909 initialize Automake. They find a BSD-compatible install program, validate build-directory sanity and timestamps, set program transform rules, configure `missing`/`install_sh`, locate `strip`, `mkdir -p`, `awk`, and `make`, determine include syntax and dependency tracking, configure silent rules, define package identity, set Automake helper variables, probe C dependency mode, validate `rm -f`, parse maintainer mode, compute absolute libvtv/toplevel source/build paths, calculate `toolexecdir`/`toolexeclibdir`, and check runtime functions such as `__secure_getenv`, `secure_getenv`, `getexecname`, and `__fortify_fail`.
12. Lines 4916-5906 repeat compiler setup in the context needed by later checks and add C++ discovery. They locate/validate `CC`, probe GNU C and C89 support again, then locate `CXX`, detect GNU C++, set default `CXXFLAGS`, and determine C++ dependency mode.
13. Lines 5906-6194 set assembler defaults (`CCAS`, `CCASFLAGS`), locate `as`, `ar`, and `ranlib`, then begin libtool configuration with `enable_dlopen=yes`, whitespace-in-path warning, libtool macro version metadata, `ltmain`, quoting substitutions, and string-printing support.
14. Lines 6200-7342 continue early libtool setup: find non-truncating `sed`, `fgrep`, linker `ld`, determine whether `ld` is GNU, find `nm` or `dumpbin`, detect the `nm` interface, set symlink behavior, estimate maximum command-line length, test shell XSI and `+=` support, set ASCII/EBCDIC newline transforms, choose reload commands, locate `objdump`, and select a dependency-library check method by host OS.
15. Lines 7345-8050 detect clang/LLVM archive plugin support. The script checks `__clang__`, locates `llvm-config`, searches for `LLVMgold.so` for clang, falls back to GCC LTO plugin names, validates archive creation with `ar --plugin`, and appends plugin options to `AR`/`RANLIB` where supported.
16. Lines 8051-8379 define old static archive commands, Darwin archive extraction locking, `LTCC`/`LTCFLAGS`, raw symbol parsing from `nm` output, and `--enable-libtool-lock`.
17. Lines 8379-9083 apply platform-specific linker setup through the beginning of Darwin tool handling. The script adjusts `LD` for HP-UX, IRIX, selected 32/64-bit Linux/KFreeBSD/Solaris/SCO modes, sets `need_locks`, locates Darwin tools (`dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`) when applicable, and stops after printing the `checking for -single_module linker flag` message.

## State And Data Flow

- Package identity flows from `PACKAGE_NAME`, `PACKAGE_TARNAME`, `PACKAGE_VERSION`, `PACKAGE_STRING`, `PACKAGE_URL`, later `PACKAGE=libvtv`, and `VERSION=1.0` into `confdefs.h`, help text, and substitution variables.
- Source/build identity flows through `srcdir`, `ac_aux_dir`, `build`, `host`, `target`, `*_alias`, `*_cpu`, `*_vendor`, `*_os`, `*_noncanonical`, `libvtv_builddir`, `libvtv_srcdir`, `toplevel_builddir`, and `toplevel_srcdir`.
- Build-mode state includes `cross_compiling`, `multilib`, `multi_basedir`, `version_specific_libs`, `use_vtable_verify`, dependency-tracking conditionals, silent-rules verbosity, maintainer-mode conditionals, `with_toolexeclibdir`, `toolexecdir`, and `toolexeclibdir`.
- Compiler state is repeatedly reset around language probes via `ac_ext`, `ac_cpp`, `ac_compile`, `ac_link`, and `ac_compiler_gnu`. Results are cached in `ac_cv_*`, `am_cv_*`, `libvtv_cv_*`, `clang_cv_*`, and `lt_cv_*` variables.
- `confdefs.h` accumulates preprocessor definitions for package metadata, standard headers, system extension macros, and detected runtime functions. Temporary probe files are consistently named `conftest.*` and removed after use or by the exit trap.
- Tool discovery state flows through prefixed and unprefixed searches. When cross-compiling and an unprefixed tool is selected, `ac_tool_warned` suppresses repeated warnings.
- Libtool state established here includes `macro_version`, `macro_revision`, `ltmain`, `with_gnu_ld`, `LD`, `NM`, `DUMPBIN`, `LN_S`, `max_cmd_len`, `reload_flag`, `reload_cmds`, `OBJDUMP`, `deplibs_check_method`, `file_magic_cmd`, `plugin_option`, `AR_FLAGS`, `old_archive_cmds`, `old_postinstall_cmds`, `old_postuninstall_cmds`, `lock_old_archive_extraction`, symbol-transformation pipelines, and `need_locks`.
- Solaris-specific libvtv support intends to cache init-priority support through `libvtv_cv_init_priority`, but the compile result assigns `libgcc_cv_init_priority`; this visible mismatch means the printed/cached `libvtv_cv_init_priority` result may not reflect the just-computed value in this chunk.

## Dependencies

- Autoconf/Automake auxiliary scripts under `$srcdir`, `$srcdir/..`, or `$srcdir/../..`: `install-sh`, `install.sh`, `shtool`, `config.guess`, `config.sub`, `configure`, `missing`, `depcomp`, `compile`, and `ltmain.sh`.
- Libvtv target policy file: `${srcdir}/configure.tgt`, sourced directly and expected to set or affect `VTV_SUPPORTED`.
- GCC/libstdc++ tree layout: raw C++ flags point at `../libstdc++-v3/include`, `../libstdc++-v3/include/$(target_noncanonical)`, `../libstdc++-v3/libsupc++`, and `../libstdc++-v3/src/libstdc++.la`.
- Standard shell and filesystem tools: `sh`, `sed`, `expr`, `tr`, `grep`, `egrep`, `fgrep`, `sort`, `uniq`, `diff`, `mkdir`, `rm`, `ln`, `cp`, `mv`, `chmod`, `hostname`, `uname`, `ls`, `awk`, `make`, `sleep`, and optionally `file`, `sysctl`, `getconf`, and platform-specific `/usr/bin/file` or `/sbin/sysconfig`.
- Toolchain dependencies: C compiler, C++ compiler, C preprocessor, linker, assembler, archiver, ranlib, strip, nm or dumpbin, objdump, optional `llvm-config`, and optional Darwin tools `dsymutil`, `nmedit`, `lipo`, `otool`, and `otool64`.
- Platform assumptions are encoded in host/build OS cases for Cygwin/MinGW, Darwin/Rhapsody, Linux/KFreeBSD, Solaris, HP-UX, IRIX, SCO, BSDs, AIX, QNX, and others.

## Risks And Edge Cases

- This is generated code. Manual edits to `sources/gcc/libvtv/configure` are likely to be overwritten by Autoconf/libtool regeneration and should normally be made in the source `.m4`/`configure.ac` inputs instead.
- The parser supports abbreviated options and uses `eval` for option/env assignment. It rejects invalid names, but unusual quoting, shell metacharacters, and path characters still drive many compatibility checks.
- Cache handling is strict: changing precious variables between cached runs triggers a hard error and instructs the user to remove the cache or run `make distclean`.
- Many probes compile, link, or run generated C/C++ programs. In cross builds, runtime probes are skipped or converted into conservative answers, so correctness depends on cache defaults and host triplet handling.
- `configure.tgt` is sourced as shell code from `srcdir`; a missing or incompatible target policy file would break VTV support detection.
- `--enable-vtable-verify=yes` only enables the Automake conditionals if `VTV_SUPPORTED=yes`; otherwise the request silently leaves `use_vtable_verify=no` in this visible range.
- The Solaris init-priority check appears internally inconsistent: it tests cache variable `libvtv_cv_init_priority` but assigns `libgcc_cv_init_priority`. That can leave `libvtv_cv_init_priority` empty even after the compile probe, affecting the subsequent `xno` comparison and result reporting.
- Tool discovery mutates commands such as `CC`, `AR`, and `RANLIB` by adding wrappers, C89 mode flags, or LTO plugin flags. Downstream build steps inherit those command strings verbatim.
- Automake dependency-mode tests create nested temporary directories and rely on compiler warning text not matching `ignoring option` or `not supported`; noisy or unusual compilers can select `none`.
- Libtool platform logic has many host-specific branches and file-format probes. Incorrect `host`/`build` triplets, missing `file`, incompatible `nm`, or nonstandard compiler output can degrade dependency recognition or linker mode selection.
- The chunk ends immediately after emitting the `-single_module` check prompt, before the actual Darwin linker probe body. Any conclusions about Darwin single-module, exported-symbol-list, or later libtool shared-library support require the next chunk.

## Unresolved Cross-Chunk References

- The `lt_cv_apple_cc_single_mod` probe begins at line 9082/9083 and continues after this chunk; its result and follow-on Darwin linker checks are not visible here.
- Later chunks must complete libtool shared/static library policy, PIC/static compiler flags, generated `libtool` script emission, C++ tag configuration, final `config.status` generation, and Makefile/config header output.
- Options registered but not fully resolved in this chunk include `--enable-shared`, `--enable-static`, `--with-pic`, `--enable-fast-install`, `--enable-darwin-at-rpath`, `--enable-cet`, and `--with-gcc-major-version-only`.
- Variables prepared here and consumed later include `ENABLE_VTABLE_VERIFY_*`, `LIBSTDCXX_RAW_CXX_*`, `toolexeclibdir`, `toolexecdir`, `CCDEPMODE`, `CXXDEPMODE`, `AS`, `AR`, `AR_FLAGS`, `RANLIB`, `STRIP`, `LD`, `NM`, `OBJDUMP`, `LLVM_CONFIG`, `plugin_option`, `deplibs_check_method`, symbol-pipe variables, `need_locks`, and Darwin tool variables.
- `ac_config_commands` already contains `default-1` and `depfiles`; the actual command bodies and emitted files are handled later.
