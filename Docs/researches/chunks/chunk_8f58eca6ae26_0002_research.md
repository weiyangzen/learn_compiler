# Chunk Research: chunk_8f58eca6ae26_0002

Source path: `sources/gcc/libstdc++-v3/configure`  
Line range: 9028-17205

## Scope Summary

This chunk begins in the middle of the Autoconf `STDC_HEADERS` probe and then covers a large generated configure section for libtool setup, C and C++ linker capability discovery, and early libstdc++ runtime configuration. It establishes header feature macros, shared/static library build policy, libtool archive/link commands for many host OS families, C++ preprocessor sanity checks, C++ libtool tag variables, hosted/freestanding libstdc++ mode, PCH support, threading headers, atomic-word and shared_ptr lock policy decisions, decimal float and `__float128` support, section-splitting flags, C stdio backend selection, and C locale/NLS setup. The chunk ends mid-body in the `gettext` library search loop, so the final `USE_NLS` result and `_GLIBCXX_USE_NLS` definition are resolved in the next chunk.

## APIs and Configure Interfaces

- `STDC_HEADERS` and standard header probes:
  - Completes runtime validation of ANSI-compatible `ctype.h` behavior for `ac_cv_header_stdc`.
  - Defines `STDC_HEADERS` if all prior/header/runtime checks remain positive.
  - Checks `sys/types.h`, `sys/stat.h`, `stdlib.h`, `string.h`, `memory.h`, `strings.h`, `inttypes.h`, `stdint.h`, `unistd.h`, and `dlfcn.h`, defining `HAVE_*` macros in `confdefs.h`.
- Libtool user options:
  - `--enable-shared[=PKGS]` sets `enable_shared`, defaulting to `yes`.
  - `--enable-static[=PKGS]` sets `enable_static`, defaulting to `yes`.
  - `--with-pic[=MODE]` sets `pic_mode`, defaulting to `default`.
  - `--enable-fast-install[=PKGS]` sets `enable_fast_install`, defaulting to `yes`.
  - `--enable-darwin-at-rpath` appears inside libtool host logic to control Darwin install names.
- Libtool output contract:
  - Sets `LIBTOOL_DEPS="$ltmain"` and `LIBTOOL='$(SHELL) $(top_builddir)/libtool'`.
  - Detects `objdir` as `.libs` or `_libs`, defines `LT_OBJDIR`.
  - Initializes libtool globals such as `ofile=libtool`, `can_build_shared=yes`, `libext=a`, `with_gnu_ld`, `MAGIC_CMD`, `compiler_DEFAULT`, `lt_prog_compiler_pic`, `lt_prog_compiler_static`, and many archive/hardcode/link command variables.
  - Populates C and C++ libtool tag variables including `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `hardcode_*`, `whole_archive_flag_spec`, `postdeps_CXX`, `predep_objects_CXX`, `postdep_objects_CXX`, and the `_CXX` suffixed variants.
- Libstdc++ user options:
  - `--enable-hosted-libstdcxx` and alias `--enable-libstdcxx-hosted` decide hosted versus freestanding library mode; conflicting explicit values are fatal.
  - `--enable-libstdcxx-verbose` controls `_GLIBCXX_VERBOSE`.
  - `--enable-libstdcxx-pch` controls PCH generation, defaulting to hosted mode.
  - `--with-libstdcxx-lock-policy={atomic,mutex,auto}` controls shared_ptr reference-count lock policy.
  - `--enable-cstdio={stdio,stdio_posix,stdio_pure}` selects the stdio backend behavior.
  - `--enable-clocale={generic,gnu,ieee_1003.1-2001,newlib,yes,no,auto}` selects or probes C locale support.
  - `--enable-nls` toggles native language support, defaulting to `yes`.

## Control Flow

1. The chunk resumes `AC_HEADER_STDC`-style logic. If `ac_cv_header_stdc=yes`, it runs a non-cross runtime test checking `islower` and `toupper` across all byte values; failure sets `ac_cv_header_stdc=no`.
2. Header checks define core availability macros, then the script enters libtool option normalization for shared/static/PIC/fast-install.
3. Libtool bootstrap discovers the object directory, applies AIX `COLLECT_NAMES` handling, initializes compiler/linker defaults, computes `cc_basename`, and optionally finds the `file` command for `file_magic` dependency checks.
4. The script switches to C test language and records compile/link boilerplate so later flag probes can distinguish real warnings from normal compiler noise.
5. C libtool probing:
   - For GCC, it tries `-fno-builtin` plus optionally `-fno-rtti -fno-exceptions`.
   - It computes PIC, static, and linker-wrapper flags from `host_os`, `host_cpu`, compiler basename, and `GCC`.
   - It verifies the PIC flag and static flag by compiling/linking test programs.
   - It checks support for `-c -o file.o`; if unsupported and locks are enabled, it probes hard-link locking.
   - It configures dynamic linker/archive command variables through large `case $host_os` blocks for GNU ld and native linkers.
   - It checks dynamic loading libraries/functions (`dlopen`, `shl_load`, `dld_link`) and prepares `lt_cv_dlopen*` state.
   - It reports whether libtool supports shared libraries, then reconciles `enable_shared` and `enable_static`, including AIX exceptions.
6. C++ setup:
   - If `CXX` is usable, it discovers and validates `CXXCPP`; otherwise it sets `_lt_caught_CXX_error=yes`.
   - It initializes C++ libtool tag defaults, switches to C++ tests, saves C compiler/linker state, and redetects GNU/non-GNU `LD` for C++.
   - It builds C++ archive/link/hardcode policy through C++-specific branches and host cases, then restores saved C-side linker state near the end of libtool tag setup.
7. Post-libtool libstdc++ glue:
   - Sets `lt_host_flags` for Windows-like hosts, choosing `toolexeclibdir` versus `bindir` based on cross-host/native context.
   - Exposes Automake condition variables for Darwin/rpath and Darwin OS detection.
   - Adds vtable verification start/end objects to C++ predeps/postdeps when enabled.
   - Converts libtool C++ PIC/shared flags into `glibcxx_lt_pic_flag`, `glibcxx_compiler_pic_flag`, and `glibcxx_compiler_shared_flag`, then overrides `lt_prog_compiler_pic_CXX` and resets `pic_mode`.
   - Removes `-lstdc++` from `postdeps_CXX`, important for cross builds.
8. Libstdc++ runtime feature flow:
   - Determines hosted/freestanding mode and defines `_GLIBCXX_HOSTED`; freestanding mode disables ABI checks and PCH and may add `-ffreestanding`.
   - Sets `_GLIBCXX_VERBOSE`.
   - Probes PCH support by building `conftest.h.gch`, then including a changed header that would fail without valid PCH reuse; successful support sets `glibcxx_PCHFLAGS="-include bits/stdc++.h"`.
   - Reads GCC thread model from `$CC -v`, maps it to a `gthr` header, and fails on unknown thread models.
   - Tests `_Atomic_word` support via `__atomic_fetch_add`, using link tests on supported hosts when linking is allowed, otherwise assembly inspection for unresolved `__atomic_` calls. Success defines `_GLIBCXX_ATOMIC_WORD_BUILTINS` and selects `cpu/generic/atomicity_builtins`; unresolved generic atomicity falls back to mutex with warnings.
   - Determines `libstdcxx_atomic_lock_policy`; auto chooses atomic if CAS2/CAS4 compiler macros are available, except RISC-V defaults to mutex for ABI compatibility while AMDGCN/NVPTX force the positive path. Atomic policy defines `HAVE_ATOMIC_LOCK_POLICY`.
   - Tests decimal float types and defines `_GLIBCXX_USE_DECIMAL_FLOAT` on success.
   - Tests that `__float128` is distinct from both `double` and `long double`; success adds `$(top_srcdir)/config/abi/pre/float128.ver` to `port_specific_symbol_files`.
   - Tests `-ffunction-sections -fdata-sections` under C++ with `-Werror`, setting `SECTION_FLAGS` on success.
   - Selects the stdio backend and assigns `CSTDIO_H`, `BASIC_FILE_H`, and `BASIC_FILE_CC`; `stdio_pure` also defines `_GLIBCXX_USE_STDIO_PURE`.
   - Selects locale model from explicit option or target defaults, validates GNU locale against glibc >= 2.3 and not uClibc, probes `strxfrm_l`, `strerror_l`, and `strerror_r`, assigns locale implementation source/header variables, and begins gettext/NLS probing.

## State and Outputs

- `confdefs.h` definitions produced in this chunk include:
  - `STDC_HEADERS`, `HAVE_SYS_TYPES_H`, `HAVE_SYS_STAT_H`, `HAVE_STDLIB_H`, `HAVE_STRING_H`, `HAVE_MEMORY_H`, `HAVE_STRINGS_H`, `HAVE_INTTYPES_H`, `HAVE_STDINT_H`, `HAVE_UNISTD_H`, `HAVE_DLFCN_H`.
  - `LT_OBJDIR`.
  - `_GLIBCXX_HOSTED`, `_GLIBCXX_VERBOSE`, `_GLIBCXX_ATOMIC_WORD_BUILTINS`, `HAVE_ATOMIC_LOCK_POLICY`, `_GLIBCXX_USE_DECIMAL_FLOAT`, `_GLIBCXX_USE_STDIO_PURE`, `HAVE_STRXFRM_L`, `HAVE_STRERROR_L`, `HAVE_STRERROR_R`, `HAVE_LIBINTL_H`.
- Build-mode state:
  - `enable_shared`, `enable_static`, `enable_fast_install`, `pic_mode`, `can_build_shared`.
  - AIX branches can force static off when shared libraries are enabled.
  - If shared libraries cannot be built, `enable_shared` is forced to `no`; if shared is off, static is forced to `yes`.
- Libtool command state:
  - C and C++ archive commands, export-symbol commands, module commands, hardcode behavior, rpath/runpath variables, whole-archive flags, dynamic loader library variables, and fast-install behavior are populated primarily by host OS/linker cases.
  - `_CXX` suffixed variables mirror or specialize C state for the C++ tag.
- Libstdc++ configuration state:
  - `lt_host_flags`, `ENABLE_DARWIN_AT_RPATH_TRUE/FALSE`, `OS_IS_DARWIN_TRUE/FALSE`.
  - `glibcxx_lt_pic_flag`, `glibcxx_compiler_pic_flag`, `glibcxx_compiler_shared_flag`.
  - `postdeps_CXX` with `-lstdc++` removed.
  - `is_hosted`, `hosted_define`, `FREESTANDING_FLAGS`, `glibcxx_PCHFLAGS`.
  - `target_thread_file`, `thread_header`, `atomicity_dir`, `libstdcxx_atomic_lock_policy`.
  - `enable_dfp`, `enable_float128`, `port_specific_symbol_files`, `SECTION_FLAGS`.
  - `CSTDIO_H`, `BASIC_FILE_H`, `BASIC_FILE_CC`.
  - `enable_clocale_flag`, `USE_NLS`, `ALL_LINGUAS`, `glibcxx_MOFILES`, `glibcxx_POFILES`, `glibcxx_localedir`.
  - Locale file variables: `CLOCALE_H`, `CLOCALE_CC`, `CCODECVT_CC`, `CCOLLATE_CC`, `CCTYPE_CC`, `CMESSAGES_H`, `CMESSAGES_CC`, `CMONEY_CC`, `CNUMERIC_CC`, `CTIME_H`, `CTIME_CC`, `CLOCALE_INTERNAL_H`.

## Dependencies

- Autoconf helper functions and shell variables defined before this chunk:
  - `ac_fn_c_try_run`, `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_cxx_try_cpp`, `ac_fn_cxx_try_compile`, `ac_fn_cxx_try_link`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_header_mongrel`, `as_fn_error`, `as_fn_executable_p`, `as_echo`, `as_tr_cpp`, `as_tr_sh`, `as_unset`.
  - Compiler/linker variables: `CC`, `CXX`, `CPP`, `CXXCPP`, `CFLAGS`, `CXXFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `GCC`, `GXX`, `LD`, `NM`, `AR`, `RANLIB`, `STRIP`, `OBJDUMP`, `DLLTOOL`.
  - Libtool variables from earlier chunks: `ltmain`, `lt_cv_prog_gnu_ld`, `deplibs_check_method`, `file_magic_cmd`, `file_magic_test_file`, `need_locks`, `old_archive_cmds`, `reload_flag`, `reload_cmds`, global symbol pipelines, and platform metadata.
  - Platform/build variables: `host`, `host_os`, `host_cpu`, `host_vendor`, `target`, `target_os`, `with_cross_host`, `with_newlib`, `with_headers`, `with_multisubdir`, `glibcxx_srcdir`, `glibcxx_builddir`, `atomic_word_dir`, `enable_vtable_verify`, `enable_abi_check`, `gcc_no_link`, `cross_compiling`.
- External programs:
  - Compiler drivers and preprocessors, shell, `sed`, `grep`/`egrep`, `awk`, `sort`, `uniq`, `diff`, `file`, `msgfmt`, linker tools, and host-specific tools such as `dump`, `dsymutil`, `dlltool`, `emxexp`, and `a2ixlibrary`.
- Source/config files referenced by generated decisions:
  - Thread headers like `gthr-posix.h`, `gthr-single.h`, and target-specific `config/.../gthr-*.h`.
  - `config/${atomic_word_dir}/atomic_word.h`, temporarily symlinked into the build directory.
  - IO files under `config/io/`.
  - Locale implementation files under `config/locale/{generic,darwin,vxworks,dragonfly,gnu,ieee_1003.1-2001,newlib}/`.
  - ABI version script `config/abi/pre/float128.ver`.

## Risks and Edge Cases

- The chunk starts and ends inside larger generated Autoconf constructs. The opening relies on prior `ac_cv_header_stdc` setup; the closing leaves `ac_cv_search_gettext`, `LIBS`, and final `USE_NLS` handling unresolved.
- Many branches are host-specific and generated. Small edits can break obscure platforms because variables such as `archive_cmds`, `hardcode_*`, `whole_archive_flag_spec`, and `enable_shared_with_static_runtimes` interact with libtool script generation later.
- Link tests are guarded by `gcc_no_link`; if a path reaches a link test after `GCC_NO_EXECUTABLES`, the script intentionally errors. The atomic-word logic has an alternate assembly path to avoid linking, but dynamic loading and gettext paths still require link availability when executed.
- The C++ preprocessor sanity check treats success on a nonexistent header as fatal, which can fail unusual preprocessors or wrapper scripts.
- The PCH probe intentionally mutates `conftest.h` after creating `conftest.h.gch`; unusual compiler PCH invalidation behavior can give false results.
- The atomic builtins assembly fallback assumes unresolved helper calls are visible as `__atomic_` in `conftest.s`; compiler output format differences can cause conservative false negatives.
- RISC-V lock policy deliberately defaults to mutex for ABI compatibility even when CAS support exists. Changing that branch is ABI-sensitive.
- `__float128` support is only accepted when it is distinct from `double` and `long double`; targets where it aliases long double will not add the float128 version script.
- The `SECTION_FLAGS` probe temporarily overwrites `CXXFLAGS` with `-g -Werror -ffunction-sections -fdata-sections`; if `CXXFLAGS` was previously unset it restores to empty by design, noted in the generated comment as suspicious.
- GNU locale is selected only for glibc >= 2.3 and not uClibc. If a Linux target fails this preprocessor test, it silently falls back to generic locale.
- NLS depends on both `msgfmt` and later `libintl.h`/`gettext` link discovery. The final success/failure state is not visible before line 17205.

## Unresolved Cross-Chunk References

- Lines before 9028:
  - The setup and earlier phases of the `STDC_HEADERS` probe, tool discovery, libtool cache variables, compiler identity, `enable_libtool_lock`, `need_locks`, `atomic_word_dir`, and host/build defaults are established before this chunk.
  - Earlier generated libtool setup also discovers initial `LD`, `NM`, `AR`, global symbol pipe behavior, `deplibs_check_method`, and `lt_cv_prog_gnu_ld`.
- Lines after 17205:
  - The `gettext` search loop continues after this chunk, assigning `ac_cv_search_gettext`, restoring `LIBS`, possibly appending `-lintl`, and finalizing `USE_NLS`.
  - `_GLIBCXX_USE_NLS` definition, allocator selection, C header strategy, wchar/C99 feature probes, symbol versioning, visibility, dual ABI, filesystem/backtrace/thread options, and final substitution/output generation occur later.
  - Any final use of `port_specific_symbol_files`, `SECTION_FLAGS`, locale variables, `glibcxx_PCHFLAGS`, and libtool command variables occurs in later Automake substitutions and `config.status` generation.
