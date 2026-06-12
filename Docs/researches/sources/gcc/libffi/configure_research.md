# Research: sources/gcc/libffi/configure

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_12c570948686_0001: lines 1-9098
- chunk_96ef7905c26a_0002: lines 9099-17217
- chunk_e48959df0844_0003: lines 17218-19693

## Synthesized Findings

### chunk_12c570948686_0001 lines 1-9098

# Chunk Research: chunk_12c570948686_0001

Source: `sources/gcc/libffi/configure`  
Line range: 1-9098

## Scope

This chunk is the first half of a generated GNU Autoconf 2.69 `configure` script for libffi 3.5.2. It covers the M4sh portability prologue, command-line parsing, help/version output, cache and `config.log` setup, reusable compiler probe functions, canonical build/host/target discovery, Automake setup, C/C++/assembler tool detection, early libtool setup, standard header checks, shared/static library option parsing, and the beginning of compiler PIC flag selection.

## APIs And Entry Points

- Script entry point: executed as `/bin/sh` with GNU-style `configure` options and `VAR=VALUE` environment overrides.
- Public command-line options parsed in this chunk include installation directories, `--build`, `--host`, `--target`, `--help`, `--version`, `--quiet`, `--cache-file`, `--config-cache`, `--srcdir`, `--enable/disable-*`, and `--with/without-*`.
- Libffi-specific and build-system options registered in `ac_user_opts` include `enable_multilib`, `enable_generated_files_in_srcdir`, `enable_dependency_tracking`, `enable_cet`, `enable_shared`, `enable_static`, `enable_darwin_at_rpath`, `enable_maintainer_mode`, trampoline/debug/raw-API options, `with_toolexeclibdir`, `enable_symvers`, and `with_gcc_major_version_only`. Many are parsed here but acted on in later chunks.
- Output/configuration products initiated here include `fficonfig.h`, `config.log`, eventual `config.status` substitutions, `LIBTOOL='$(SHELL) $(top_builddir)/libtool'`, `LIBTOOL_DEPS`, Automake depfile commands, and many substitution variables in `ac_subst_vars`.
- Reusable shell functions defined in this range:
  - `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error`.
  - `ac_fn_c_try_compile`, `ac_fn_cxx_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_func`, `ac_fn_cxx_try_cpp`, `ac_fn_cxx_try_link`, `ac_fn_c_compute_int`, and `ac_fn_c_check_header_mongrel`.
  - Libtool echo helper `func_echo_all`; larger libtool helper functions appear after this chunk.

## Control Flow

1. Lines 1-298 establish portable shell behavior. The script normalizes zsh/Bourne behavior, chooses robust echo/printf commands, discovers its own path, sanitizes environment variables such as `BASH_ENV`, may re-exec under `CONFIG_SHELL`, and selects a usable shell if needed.
2. Lines 299-633 define M4sh support functions, determine helper commands such as `expr`, `basename`, `dirname`, symlink/copy behavior, `mkdir -p`, executable tests, and shell/C preprocessor-safe name transforms.
3. Lines 634-907 declare substitution variables, accepted user options, precious variables, default installation directories, and option parser state.
4. Lines 908-1590 parse command-line arguments, validate directory arguments, infer early cross-compiling state from `--host`/`--build`, locate `srcdir` using `ac_unique_file`, print help/version text when requested, and exit early for help/version modes.
5. Lines 1606-2257 define reusable C/C++ compile, preprocess, link, run, header, function, and integer-computation probes used throughout this and later chunks.
6. Lines 2258-2600 create `config.log`, install the exit/signal trap that dumps cache/output/confdefs diagnostics, initialize `confdefs.h`, load optional site scripts, load or create the cache file, and reject changed precious-variable cache state.
7. Lines 2601-3407 start libffi's main configuration. They register `fficonfig.h`, set `FFI_VERSION_STRING=3.5.2` and `FFI_VERSION_NUMBER=30502`, default `--enable-multilib` to yes, calculate `multi_basedir`, set `cross_compiling=maybe` for multilib subdirs, find Autoconf auxiliary scripts, canonicalize build/host/target triplets, find install/mkdir/AWK/make support, initialize Automake verbosity, and parse `--enable-generated-files-in-srcdir`.
8. Lines 3408-5224 discover and validate C and C++ compilers. This includes host-prefixed and fallback compiler search, executable/object suffix detection, run-vs-cross-compile detection, GNU compiler checks, `-g` and C89 mode probing, `-c -o` support, Automake include/dependency style checks for C and C++, and restoration of saved `CFLAGS`.
9. Lines 5225-6479 begin libtool setup. They set `ltmain`, choose print/sed/grep tools, find `ld`, `nm` or `dumpbin`, detect command-line length, find `objdump`, select a dependency-library check method by platform, validate the C preprocessor, and detect clang/LLVM LTO archive plugin support.
10. Lines 6480-7517 complete early archive/symbol plumbing. They locate and augment `ar`, `strip`, and `ranlib`, apply LTO plugin options where supported, define old static archive commands, configure `LTCC`/`LTCFLAGS`, parse `nm` output into C symbol declarations, and decide whether libtool locking is enabled.
11. Lines 7518-8466 apply platform-specific linker setup and header checks. Darwin tools (`dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`) are located, Darwin linker flags are probed, ANSI C headers are tested, and `STDC_HEADERS` plus `HAVE_*` defines are emitted into `confdefs.h`.
12. Lines 8468-8898 check standard headers, parse libtool build options (`--enable-shared`, `--enable-static`, `--with-pic`, `--enable-fast-install`), set `LIBTOOL_DEPS`/`LIBTOOL`, compute `objdir`, set `LT_OBJDIR`, initialize libtool global defaults, and optionally locate `file` for `file_magic` dependency detection.
13. Lines 8889-9098 start the default C libtool compiler-tag setup. They cache compile/link boilerplate, derive `lt_prog_compiler_no_builtin_flag`, test `-fno-rtti -fno-exceptions`, initialize `lt_prog_compiler_wl`, `lt_prog_compiler_pic`, and `lt_prog_compiler_static`, and enter a `$host_os` case for GCC PIC/static flags. The range ends in the middle of that case at the `*nto* | *qnx*)` branch.

## State And Data Flow

- Core package identity: `PACKAGE_NAME`, `PACKAGE_TARNAME`, `PACKAGE_VERSION`, `PACKAGE_STRING`, `PACKAGE_BUGREPORT`, `PACKAGE`, `VERSION`, `FFI_VERSION_STRING`, and `FFI_VERSION_NUMBER`.
- Build identity: `build`, `host`, `target`, plus `*_alias`, `*_cpu`, `*_vendor`, and `*_os` derived through `config.guess`/`config.sub`.
- Build mode state: `cross_compiling`, `multilib`, `multi_basedir`, `with_multisubdir`, `enable_generated_files_in_srcdir`, dependency tracking booleans, `enable_cet`, `enable_shared`, `enable_static`, `pic_mode`, and `enable_fast_install`.
- Compiler/linker state: `CC`, `CFLAGS`, `CPP`, `CXX`, `CXXFLAGS`, `CXXCPP`, `CCAS`, `CCASFLAGS`, `LD`, `NM`, `DUMPBIN`, `OBJDUMP`, `AR`, `AR_FLAGS`, `STRIP`, `RANLIB`, `LLVM_CONFIG`, `CET_FLAGS`, and numerous `ac_cv_*`, `am_cv_*`, and `lt_cv_*` cache variables.
- Libtool state: `macro_version`, `macro_revision`, `ltmain`, `with_gnu_ld`, `lt_cv_prog_gnu_ld`, `lt_cv_deplibs_check_method`, `deplibs_check_method`, `file_magic_cmd`, `old_archive_cmds`, `old_postinstall_cmds`, `need_locks`, `objdir`, `LT_OBJDIR`, `ofile=libtool`, `can_build_shared`, `libext=a`, `lt_prog_compiler_*`, and Darwin-specific `_lt_dar_*` variables.
- Generated C test files use `confdefs.h`, `conftest.$ac_ext`, `conftest.$ac_objext`, `conftest$ac_exeext`, `conftest.err`, `conftest.i`, and temporary archives/libraries. Cleanup is centralized through explicit `rm -f` calls and the exit trap.
- `confdefs.h` accumulates preprocessor defines during configuration. In this chunk it receives package defines, `STDC_HEADERS`, header `HAVE_*` macros, `HAVE_DLFCN_H`, and `LT_OBJDIR`.

## Dependencies

- Autoconf auxiliary scripts expected under `$srcdir`, `$srcdir/..`, or `$srcdir/../..`: `install-sh`/`install.sh`/`shtool`, `config.guess`, `config.sub`, `missing`, `depcomp`, `compile`, and `ltmain.sh`.
- Standard shell tools: `sh`, `sed`, `expr`, `tr`, `grep`/`egrep`/`fgrep`, `sort`, `uniq`, `diff`, `mkdir`, `rm`, `ln`, `cp`, `mv`, `chmod`, `hostname`/`uname`, `ls`, `awk`, `make`, `sleep`, and optionally `file`.
- Toolchain programs: C compiler, C++ compiler, assembler-through-compiler, preprocessor, linker, `strip`, `ar`, `ranlib`, `nm` or `dumpbin`, `objdump`, optional `llvm-config`, and Darwin tools on Darwin/Rhapsody hosts.
- Platform-dependent probes use `/usr/bin/file`, `/bin/file`, `sysctl`, `getconf ARG_MAX`, `/sbin/sysconfig`, and host-specific linker emulations when available.

## Risks And Edge Cases

- This file is generated; direct edits are fragile because regeneration from Autoconf/libtool inputs can overwrite them.
- The option parser accepts abbreviated options and maps `--enable-*`/`--with-*` names into shell variables with `eval`; invalid names are rejected, but generated shell quoting remains sensitive to unusual paths and environment values.
- The script rejects unsafe source/build directory names and warns about whitespace in `pwd` for libtool. This can surprise builds in paths containing shell metacharacters or spaces.
- Cache consistency is strict for precious variables. Changing `CCAS`, `CPP`, `CPPFLAGS`, `CXXCPP`, or `WASM64_MEMORY64` between cached runs can force a hard error requiring cache removal or `make distclean`.
- Many probes compile, link, and sometimes run temporary programs. Cross-compiling switches behavior and can leave results dependent on cache defaults rather than runtime execution.
- C/C++ dependency-style detection creates nested temporary directories and relies on `depcomp`; unusual compilers can emit side-effect files or warnings that change selected dependency modes.
- CET detection is x86 Linux-specific and depends on `-fcf-protection`, `-mshstk`, SSE2, and assembler support for `setssbsy`; `--enable-cet=yes` hard-fails when the assembler lacks support.
- LTO plugin detection mutates `AR` and `RANLIB` command strings by appending `--plugin` when supported. Incorrect plugin discovery can break archive creation.
- Libtool dependency-library recognition can degrade to `unknown` or warn when `file` output does not match expected regexes, affecting shared-library dependency handling.
- Darwin linker feature checks build temporary dynamic libraries and archives; deployment target and old Darwin versions alter undefined-symbol handling.
- The chunk ends mid-case for PIC flag selection, so any conclusion about final `lt_prog_compiler_pic`, `lt_prog_compiler_static`, or `enable_shared` is incomplete without the next chunk.

## Unresolved Cross-Chunk References

- The `*nto* | *qnx*)` branch beginning at line 9098 continues in the next chunk, along with the rest of the host OS PIC/static flag matrix.
- Later chunks must finish libtool compiler-tag setup, generated `libtool` script emission, C++ tag configuration, target-specific libffi checks, Makefile/config.status generation, and cleanup.
- Options registered here but not fully acted on in this range include maintainer mode, Darwin `@rpath`, PAX/emulated trampolines, debug mode, struct/raw APIs, static trampolines, purify safety, target install directory, symbol versioning, GCC version path policy, and wasm64 memory mode.
- Variables prepared here and consumed later include `FFI_VERSION_*`, `multi_basedir`, `CET_FLAGS`, `GENINSRC_*`, `AMDEP_*`, `CCDEPMODE`/`CXXDEPMODE`/`CCASDEPMODE`, `LIBTOOL`, `LT_OBJDIR`, `deplibs_check_method`, `lt_prog_compiler_*`, and many `ac_subst_vars`.


### chunk_96ef7905c26a_0002 lines 9099-17217

# Chunk Research: chunk_96ef7905c26a_0002

Source path: `sources/gcc/libffi/configure`
Line range: 9099-17217

## Scope

This chunk covers the middle and late generated Autoconf shell logic for libffi configuration. It starts inside libtool's C compiler PIC/static option selection and continues through C libtool shared-library detection, dynamic-linker modeling, dlopen and strip checks, C++ libtool tag setup, libffi target feature tests, symbol-versioning policy, cache emission, Automake conditional validation, and the beginning of `config.status` generation.

The source is generated shell script. Most "APIs" are configure options, cache variables, substituted Makefile variables, generated preprocessor defines, and `config.status` commands rather than conventional functions.

## Main APIs and Outputs

- Libtool C configuration variables: `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_prog_compiler_wl`, `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `export_symbols_cmds`, `hardcode_*`, `runpath_var`, `whole_archive_flag_spec`, `archive_cmds_need_lc`, `can_build_shared`, `enable_shared`, and `enable_static`.
- Libtool C++ tag variables: `_CXX` suffixed variants such as `archive_cmds_CXX`, `lt_prog_compiler_pic_CXX`, `predep_objects_CXX`, `postdep_objects_CXX`, `postdeps_CXX`, `compiler_lib_search_path_CXX`, `hardcode_action_CXX`, `with_gnu_ld_CXX`, `GCC_CXX`, and `LD_CXX`.
- Configure options handled in this chunk include `--enable-darwin-at-rpath`, `--enable-maintainer-mode`, `--enable-pax_emutramp`, `--enable-debug`, `--enable-structs`, `--enable-raw-api`, `--enable-exec-static-tramp`, `--enable-purify-safety`, `--with-toolexeclibdir`, `--enable-symvers`, and `--with-gcc-major-version-only`.
- Generated preprocessor definitions include `SIZEOF_SIZE_T`, `HAVE_SYS_MEMFD_H`, `HAVE_MEMFD_CREATE`, `HAVE_MEMCPY`, `HAVE_ALLOCA_H`, `SIZEOF_DOUBLE`, `SIZEOF_LONG_DOUBLE`, `HAVE_LONG_DOUBLE`, `HAVE_LONG_DOUBLE_VARIANT`, `WORDS_BIGENDIAN`, `AC_APPLE_UNIVERSAL_BUILD`, assembler capability defines such as `HAVE_AS_CFI_PSEUDO_OP`, trampoline and executable mapping defines, `HAVE_ARM64E_PTRAUTH`, `EH_FRAME_FLAGS`, `HAVE_HIDDEN_VISIBILITY_ATTRIBUTE`, `FFI_DEBUG`, `FFI_NO_STRUCTS`, `FFI_NO_RAW_API`, `FFI_EXEC_STATIC_TRAMP`, `USING_PURIFY`, and `LIBFFI_GNU_SYMBOL_VERSIONING`.
- Generated/registered output actions include `ac_config_commands` entries for `libtool`, `include`, and `src`; `ac_config_files` for `include/Makefile`, `include/ffi.h`, `Makefile`, `testsuite/Makefile`, `man/Makefile`, and `libffi.pc`; and an `ac_config_links` entry for `include/ffitarget.h:src/$TARGETDIR/ffitarget.h`.
- `local.exp` is written with `SYSROOT_CFLAGS_FOR_TARGET` and `ax_cv_c_compiler_vendor` for testsuite use.

## Control Flow

The chunk begins in a compiler/host OS `case` matrix that chooses C PIC, linker-wrapper, and static-link flags. It appends `-DPIC` except for DJGPP, probes whether the PIC flag actually compiles, probes whether the static flag links, and checks compiler support for `-c -o out/file.o`. If `-c -o` is absent, it tests hard-link locking and may set `need_locks=warn`.

It then initializes a large set of shared-library policy variables and splits on whether a GNU ld-compatible interface should be used. The GNU ld path sets defaults such as `LD_RUN_PATH`, `-rpath`, `--export-dynamic`, and `--whole-archive`, then specializes archive commands for AIX, AmigaOS, BeOS, Windows-like targets, Haiku, Interix, GNU/Linux-family ELF targets, NetBSD, Solaris, SCO/UnixWare, SunOS, and a generic ELF fallback. The native linker path has a parallel host matrix for AIX, Darwin, FreeBSD, HP-UX, IRIX, OpenBSD, OS/2, OSF, Solaris, SysV, UnixWare/SCO, and others. Unsupported cases set `ld_shlibs=no`, which disables shared-library construction.

After C archive command selection, it decides whether `-lc` must be added explicitly by compiling a test object and evaluating the generated archive command under verbose flags. Dynamic linker characteristics are then selected by another `host_os` matrix, setting library naming patterns, soname patterns, shared extension commands, runtime search variables, hardcoding behavior, install hooks, and system library search paths. The Linux-family path additionally probes whether `LD_LIBRARY_PATH` overrides a linker-emitted `RUNPATH` by linking and inspecting the executable with `objdump`.

The chunk derives a `hardcode_action` of `relink`, `immediate`, or `unsupported`. This feeds `enable_fast_install`, because relinking or inherited rpaths make fast installation unsupported, while shared-library path override behavior can make it unnecessary.

If dlopen support is enabled, configure selects platform dlopen APIs such as `load_add_on`, `LoadLibrary`, `dlopen`, `dyld`, `shl_load`, or `dld_link`. For `dlopen`, it optionally links with `-ldl`/other libraries and runs self-dlopen tests when not cross compiling, including a static-link variant. It also chooses library stripping commands, then reports final shared/static library enablement.

The script restores the C compiler state and enters the C++ tag if `CXX` is usable. It checks the C++ preprocessor, initializes C++ libtool variables, re-runs linker discovery using `CXX` as `CC`, selects C++ shared-library commands by compiler and OS, extracts compiler predeps/postdeps from verbose link output, determines C++ PIC/static/`-c -o` support, builds C++ export-symbol commands, repeats explicit `-lc` detection, repeats dynamic linker modeling, calculates C++ hardcode behavior, then restores the original C compiler/linker state.

The libffi-specific section searches for `readelf`, computes `sizeof(size_t)`, sets maintainer-mode conditionals, checks `sys/memfd.h` and `memfd_create`, enables the testsuite subdir if present, sources `${srcdir}/configure.host`, and rejects unsupported hosts. It then checks common C functions/headers, floating-point type sizes, long-double availability, endianness, assembler/linker capabilities for target families, pointer authentication support, trampoline execution strategy, x86_64 unwind section support, `.eh_frame` writability, hidden visibility support, modern `makeinfo`, debug/raw/struct API options, install directories, multilib paths, target object lists, linker optimization flags, and symbol versioning.

The final visible section writes the configure cache, normalizes `prefix`/`exec_prefix`, computes `LIBOBJS`/`LTLIBOBJS`, validates required Automake conditionals, and starts writing `./config.status`. The chunk ends inside the M4sh initialization block for the generated `config.status`, during path separator detection.

## State and Side Effects

- The script mutates global shell state heavily: `CC`, `LD`, `GCC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, `ac_ext`, `ac_compile`, `ac_link`, `with_gnu_ld`, and many `lt_cv_*`/`ac_cv_*` cache variables are saved, overwritten, and restored across probes.
- Temporary files and directories include `conftest.*`, `conftest/`, `out/`, `conftest.s`, `conftest1.s`, `conftest2.c`, `conftest.o`, `conftest.so`, `local.exp`, `confcache`, and `config.status`.
- `confdefs.h` is appended throughout with feature macros that later become `config.h`.
- `can_build_shared`, `enable_shared`, `enable_static`, and `enable_fast_install` are narrowed by platform/linker results and by hardcoding behavior.
- `configure.host` is sourced in the current shell, so it can set `TARGETDIR`, `TARGET`, `SOURCES`, `tmake_file`, `UNSUPPORTED`, `HAVE_LONG_DOUBLE_VARIANT`, and other target-specific state consumed immediately afterward.
- Automake conditionals are represented as paired `*_TRUE` and `*_FALSE` variables. This chunk defines several and later verifies many, failing if a macro-defined conditional was never initialized.
- Symbol versioning state flows through `enable_symvers`, linker flavor booleans (`libat_ld_is_gold`, `libat_ld_is_lld`, `libat_ld_is_mold`), `libat_gnu_ld_version`, `libat_shared_libgcc`, and the `LIBFFI_BUILD_VERSIONED_SHLIB*` conditionals.

## Dependencies

- Autoconf and Automake support functions/macros emitted earlier in `configure`, including `as_fn_error`, `as_fn_executable_p`, `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_cxx_try_cpp`, `ac_fn_cxx_try_link`, `ac_fn_c_check_func`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_compute_int`, `as_fn_append`, and echo/logging helpers.
- Tool variables found or initialized earlier: `CC`, `CXX`, `CXXCPP`, `CPP`, `LD`, `NM`, `AR`, `RANLIB`, `STRIP`, `OBJDUMP`, `READELF`, `MAKEINFO`, `AWK`, `SED`, `GREP`, `EGREP`, `ECHO`, `RM`, `LN_S`, `install_prog`, and path variables.
- Host/target identity variables: `host`, `host_os`, `host_cpu`, `host_vendor`, `target`, `target_os`, `target_alias`, `with_cross_host`, `with_multisubdir`, `multilib`, `ac_tool_prefix`, and Darwin deployment variables.
- Libtool runtime substitutions and helper functions used by generated command strings, such as `func_echo_all`, `$global_symbol_pipe`, `$lt_NL2SP`, `$Xsed`, `$wl`, `$pic_flag`, `$convenience`, `$libobjs`, `$deplibs`, `$compiler_flags`, `$output_objdir`, `$soname`, and `$verstring`.
- Target-specific libffi metadata comes from `${srcdir}/configure.host` and `src/$TARGETDIR` files, especially `ffitarget.h`, source lists, and target makefile fragments.

## Risks and Edge Cases

- The chunk starts mid-libtool logic. The initial values for `GCC`, `lt_prog_compiler_can_build_shared`, compiler identity, `lt_simple_*_test_code`, and many tool variables are established before line 9099.
- Many probes execute compiler or linker commands via `eval` after textual command construction. Misquoted flags, paths with shell metacharacters, or unusual compiler wrappers can affect test accuracy.
- Several checks are skipped, weakened, or forced under cross compilation. Endianness and self-dlopen tests have special cross-compile behavior that can produce conservative or cache-dependent results.
- C and C++ libtool state share unsuffixed variables at several points. Incorrect save/restore order around the C++ tag would corrupt the C configuration, linker selection, or cache variables.
- The dynamic-linker and archive-command matrices encode many old platform quirks. A host pattern that is too broad or too narrow can silently disable shared libraries or choose commands that only fail during build.
- The Linux `ld.so.conf` parser shells out through `awk` and `cat` against `/etc/ld.so.conf` include patterns. It is intended for configure-time discovery but can miss complex loader configuration.
- `--enable-darwin-at-rpath` is forced off for old Darwin/macOS and forced on for Darwin 15+/macOS 10.11+ defaults. User intent can be overridden for compatibility.
- C++ dependency extraction depends on parsing verbose compiler/linker output and detecting where `conftest.o` appears. Compiler output format changes can lose required predep/postdep objects or libraries.
- Some temporary files are created with direct shell redirection in the generated script. Interrupted configure runs can leave stale `conftest*` or partial cache/status files.
- Symbol versioning requires shared libraries, a usable linker, and shared `libgcc_s`; otherwise requested versioning is downgraded to `no` with warnings.
- The section contains generated duplication, such as repeated `-c -o` checks and duplicated `FFI_DEBUG` conditional validation. These are normal Autoconf/libtool artifacts but increase maintenance noise.

## Unresolved Cross-Chunk References

- Lines before 9099 contain the beginning of libtool setup, initial compiler/tool discovery, `enable_shared`/`enable_static` defaults, cache initialization, and the start of the C PIC selection matrix.
- Lines after 17217 contain the rest of `config.status` generation, substitution serialization, libtool script emission, file creation, link creation, and final command execution.
- The actual semantics of generated libtool commands depend on `ltmain.sh` behavior and Makefile substitutions emitted later in the file.
- `${srcdir}/configure.host` is sourced but not included in this chunk; target-specific values for `TARGET`, `TARGETDIR`, `SOURCES`, `tmake_file`, `UNSUPPORTED`, and long-double variants must be researched separately.
- Generated headers and makefiles named here (`include/ffi.h`, `include/ffitarget.h`, `Makefile`, `libffi.pc`, and target `tmake_file` fragments) are outside this chunk.
- Earlier macros define option parsing for some variables consumed here, including defaults for `enable_dlopen`, `enable_fast_install`, `enable_shared`, `enable_static`, `with_gnu_ld`, and Darwin/linker helper variables.


### chunk_e48959df0844_0003 lines 17218-19693

# Chunk Research: chunk_e48959df0844_0003

Source path: `sources/gcc/libffi/configure`
Line range: 17218-19693

## Scope

This chunk is the generated tail of the libffi `configure` script that writes and then optionally executes `config.status`. It contains the portable shell runtime embedded into `config.status`, argument parsing for `config.status`, instantiation logic for configured files/headers/links/commands, Automake depfile bootstrapping, libtool script generation, and final handoff from `configure` to `config.status`.

## APIs and Generated Interfaces

- `config.status` command-line interface is emitted here with `--help`, `--version`, `--config`, `--quiet/--silent`, `--debug`, `--recheck`, `--file=FILE[:TEMPLATE]`, and `--header=FILE[:TEMPLATE]` handling. Positional tags select explicit targets from the generated target map.
- Portable helper functions are embedded for `config.status`: `as_fn_error`, `as_fn_set_status`, `as_fn_exit`, `as_fn_unset`, `as_fn_append`, `as_fn_arith`, `as_fn_mkdir_p`, and `as_fn_executable_p`.
- Generated substitution machinery exposes two internal AWK scripts:
  - `subs.awk`, derived from `ac_subst_vars`, expands `@VAR@` substitutions in configured files.
  - `defines.awk`, derived from `confdefs.h`, rewrites `#define` and `#undef` lines in generated headers.
- The explicit target API maps tags to outputs: `fficonfig.h`, `include/Makefile`, `include/ffi.h`, top-level `Makefile`, `testsuite/Makefile`, `man/Makefile`, `libffi.pc`, `include/ffitarget.h`, and command tags `default-1`, `depfiles`, `libtool`, `include`, and `src`.
- The generated libtool script interface declares `available_tags="CXX "` and emits both default C compiler configuration and a CXX tag configuration section.

## Control Flow

1. The chunk begins inside the here-document used to create `config.status`, setting up portable shell behavior: path separator, `IFS`, discovery of the running script path, environment sanitization, locale normalization, and portable basename/dirname/expr fallbacks.
2. It writes the main body of `config.status`, including saved invocation metadata, usage/version text, and serialized configuration state such as `srcdir`, `INSTALL`, `MKDIR_P`, `AWK`, compiler/tool variables, multilib state, target triplets, and libtool configuration variables.
3. `config.status` parses options. Recheck requests rebuild by executing the original `configure` command with `--no-create --no-recursion`; file and header options append to `CONFIG_FILES` or `CONFIG_HEADERS`; unknown options fail through `as_fn_error`.
4. If no explicit targets were requested, default `CONFIG_FILES`, `CONFIG_HEADERS`, `CONFIG_LINKS`, and `CONFIG_COMMANDS` are restored from the serialized defaults.
5. A temporary build-tree directory is created under `./confXXXXXX` or `./conf$$-$RANDOM`, with traps to remove it unless `--debug` was used.
6. If `CONFIG_FILES` is non-empty, substitution AWK code is built. The script chooses a delimiter absent from the substitution data, emits escaped string data in bounded chunks, normalizes carriage returns for Cygwin/awk behavior, and optionally installs a `VPATH` sed cleanup when `srcdir=.`.
7. If `CONFIG_HEADERS` is non-empty, `confdefs.h` is converted into `defines.awk`, preserving function-like macros and backslash-newline continuations. Later header generation runs this AWK script against header templates.
8. The main instantiation loop iterates over combined tagged work from files, headers, links, and commands. It resolves mode (`:F`, `:H`, `:L`, `:C`), parses source/input lists, creates output directories, computes build/source-relative path variables, then dispatches mode-specific generation.
9. File generation applies sed substitutions for path variables and optional `datarootdir` compatibility substitutions, pipes through `subs.awk`, writes to a temporary output, warns about unresolved `datarootdir` use, and atomically moves the result to the target.
10. Header generation prefixes the generated-input comment, runs `defines.awk`, avoids rewriting unchanged headers by `diff`, and writes an Automake `stamp-hN` file.
11. Link generation resolves source paths relative to `srcdir`, removes the destination, then tries symlink, hard link, and copy in that order.
12. Command generation dispatches special cases:
    - `default-1` sources `${multi_basedir}/config-ml.in` when the top-level `Makefile` was regenerated.
    - `depfiles` creates missing Automake dependency include files as `# dummy`.
    - `libtool` emits the complete libtool script from quoted configuration values and `ltmain.sh`.
    - `include` and `src` create the include/source directories needed by generated libffi headers.
13. After writing `config.status`, `configure` checks write success, temporarily closes its `config.log` file descriptor, runs `$SHELL $CONFIG_STATUS` unless `no_create=yes`, reopens `config.log`, and reports any unrecognized options if option checking is enabled.

## State and Data

- Persistent outputs produced through this chunk include `$CONFIG_STATUS`, configured files, configured headers, configured links, `libtool`, `include`, `src`, `src/$TARGETDIR`, Automake dependency files, and header stamp files.
- Temporary state includes `conf$$*` probes, `conf$$subs.sh`, `conf$$subs.awk`, `ac_tmp/subs1.awk`, `ac_tmp/subs.awk`, `ac_tmp/defines.awk`, `ac_tmp/out`, and `${ofile}T` for libtool generation.
- Serialized configure state is extensive. Important families include compiler selections (`CC`, `CXX`, `GFORTRAN`, `GDC`), build/host/target variables, libtool mode flags (`enable_shared`, `enable_static`, `pic_mode`, `fast_install`), tool paths (`SED`, `GREP`, `LD`, `NM`, `AR`, `RANLIB`, `STRIP`, `OBJDUMP`), linker/archive command templates, library path and rpath policy, and CXX-specific variants of those variables.
- File descriptor state is important: fd 6 is status/progress output, fd 5 is `config.log`, and `configure` redirects fd 5 to `/dev/null` while invoking `config.status` to avoid DOS file-locking issues.
- Shell behavior state is normalized through `LC_ALL=C`, `LANGUAGE=C`, unset `CDPATH`, unset nuisance environment variables, and zsh `NO_GLOB_SUBST` where needed.

## Dependencies

- Requires portable POSIX shell utilities: `sed`, `awk`, `expr`, `grep`, `tr`, `diff`, `mkdir`, `rm`, `mv`, `cp`, `ln`, `chmod`, `hostname` or `uname`, plus shell features probed at runtime.
- Depends on earlier chunks to define `CONFIG_STATUS`, `as_write_fail`, `ac_write_fail`, `as_echo`, `as_nl`, `PATH_SEPARATOR` context, `ac_config_files`, `ac_config_headers`, `ac_config_links`, `ac_config_commands`, `ac_configure_args`, `ac_subst_vars`, `confdefs.h`, and all serialized libtool/configure variables.
- Depends on project files and templates outside this chunk: configured `.in` files, `confdefs.h`, `${multi_basedir}/config-ml.in`, and `$ac_aux_dir/ltmain.sh`.
- The `include/ffitarget.h` link depends on `src/$TARGETDIR/ffitarget.h`, where `TARGETDIR` is set before this chunk or serialized into `config.status`.
- Libtool generation depends on earlier libtool probes and substitutions producing both default and CXX-specific variables.

## Risks and Edge Cases

- This is generated Autoconf/Libtool shell code; manual edits are fragile because quoting depth, here-document boundaries, and delayed variable expansion are tightly coupled.
- Many code paths use `eval` and shell-generated scripts (`conf$$subs.sh`, sed substitutions, libtool command templates). Incorrect quoting in earlier variable values can break generation or change execution semantics.
- The substitution delimiter is selected by repeated probing. Extremely pathological substitution values can exhaust retries and fail with `could not make $CONFIG_STATUS`.
- File generation deletes targets before moving temporary outputs into place. A failed `mv` after `rm -f "$ac_file"` can leave an output missing.
- Header generation handles unchanged files carefully, but missing input templates or broken `defines.awk` generation abort configuration.
- Link generation removes the destination before attempting symlink/hardlink/copy. If all three fail, the original destination is gone.
- `depfiles` scans generated Makefiles using sed/grep assumptions about Automake comments and dependency include syntax; heavily post-processed Makefiles may be skipped or parsed incorrectly.
- The libtool generation path depends on `ltmain.sh` containing the marker `# Generated shell functions inserted here`. If the marker is absent or the file is unreadable, libtool creation fails.
- Platform-specific workarounds exist for Cygwin carriage returns, DJGPP CR/LF handling, AIX collect2 behavior, zsh glob substitution, SunOS default assignment behavior, DOS config.log locking, and shells lacking efficient append/arithmetic. These branches are high compatibility surface.

## Unresolved Cross-Chunk References

- The start of this chunk continues from prior `config.status` generation; earlier chunks define the opening here-doc state, `CONFIG_STATUS`, and many `ac_*`/`lt_*` variables used here.
- Feature-test results and `confdefs.h` contents are defined before this range. This chunk only serializes and consumes them for output generation.
- The full list of `ac_subst_vars` comes from earlier configure logic and determines what `subs.awk` substitutes.
- The source templates for generated files (`Makefile.in`, `include/ffi.h.in`, `libffi.pc.in`, and others) are not visible here.
- Libtool behavior after the generated helper insertion is mostly delegated to `$ac_aux_dir/ltmain.sh`; this chunk controls assembly and configuration values, not the full runtime implementation.
- The end of the overall `configure` file appears at line 19693, but the meaning of `no_create`, `silent`, `ac_unrecognized_opts`, and `enable_option_checking` comes from earlier option parsing chunks.

