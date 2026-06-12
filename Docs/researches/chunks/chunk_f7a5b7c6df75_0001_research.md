# Chunk Research: chunk_f7a5b7c6df75_0001

Source path: `sources/gcc/libitm/configure`  
Line range: 1-8958

## Scope and Purpose

This chunk is the opening half of the generated Autoconf 2.69 `configure` script for GCC's GNU TM Runtime Library (`libitm`). It establishes portable shell behavior, parses user options, initializes `config.log` and `confdefs.h`, canonicalizes build/host/target triplets, sets Automake/libtool state, discovers compilers and binutils, and begins platform capability checks. The line range ends in the middle of the standard header probe loop, so the final config header definitions from that loop continue in the next chunk.

The script is generated code, but it exposes the package-level configuration API through command-line options and environment variables. It will ultimately create `config.h`, `Makefile`, and libtool-related outputs later in the file; this chunk prepares most of the state consumed by that later output generation.

## Public Configuration API

The user-visible API in this chunk is primarily the command-line and environment interface:

- Standard Autoconf directory and control options: `--prefix`, `--exec-prefix`, `--bindir`, `--libdir`, `--host`, `--build`, `--target`, `--srcdir`, `--cache-file`, `--config-cache`, `--help`, `--version`, `--no-create`, `--no-recursion`, and `--silent`.
- Package and GCC runtime options registered in `ac_user_opts`: `--enable-version-specific-runtime-libs`, `--enable-generated-files-in-srcdir`, `--enable-silent-rules`, `--enable-multilib`, `--with-toolexeclibdir`, `--enable-dependency-tracking`, `--enable-shared`, `--enable-static`, `--with-pic`, `--enable-fast-install`, `--with-gnu-ld`, `--enable-libtool-lock`, `--enable-darwin-at-rpath`, `--enable-maintainer-mode`, `--enable-linux-futex`, `--enable-tls`, `--enable-symvers`, `--enable-werror`, `--enable-cet`, and `--with-gcc-major-version-only`.
- Influential environment variables in this chunk include `CC`, `CFLAGS`, `CPP`, `CPPFLAGS`, `CXX`, `CXXFLAGS`, `CXXCPP`, `CCAS`, `CCASFLAGS`, `LDFLAGS`, `LIBS`, `AR`, `NM`, `RANLIB`, `STRIP`, `LD`, `OBJDUMP`, `DUMPBIN`, `LLVM_CONFIG`, `MAKE`, `MAKEINFO`, `INSTALL`, `MKDIR_P`, and `CONFIG_SITE`.
- Substitution variables registered early include future libitm-specific outputs such as `ARCH_ARM_TRUE/FALSE`, `ARCH_X86_TRUE/FALSE`, `ARCH_X86_AVX_TRUE/FALSE`, `ARCH_FUTEX_TRUE/FALSE`, `link_itm`, `XCFLAGS`, `XLDFLAGS`, `config_path`, `HWCAP_LDFLAGS`, `LIBITM_BUILD_VERSIONED_SHLIB_*`, and `get_gcc_base_ver`, though most of those are assigned in later chunks.

The chunk defines reusable generated shell APIs:

- `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error` provide portable shell operations used throughout the rest of `configure`.
- `ac_fn_c_try_compile`, `ac_fn_cxx_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_cxx_try_cpp`, `ac_fn_c_try_link`, `ac_fn_cxx_try_link`, `ac_fn_c_try_run`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_func`, `ac_fn_c_check_type`, `ac_fn_c_compute_int`, and `ac_fn_c_check_decl` wrap compiler/preprocessor/linker/run tests and cache-result assignment.
- Libtool helper state starts here, including `func_fallback_echo`, `func_echo_all`, global symbol parsing pipelines, old archive commands, reload commands, and Darwin-specific tool/link flag probes.

## Control Flow

Execution starts with M4sh bootstrap and shell normalization. The script enforces Bourne/POSIX-like behavior, finds its own path, unsets dangerous environment variables, sets `LC_ALL=C`, and may re-exec under `CONFIG_SHELL` or a discovered modern shell if the current shell fails required feature tests. It also constructs portable `echo`, `expr`, `basename`, `dirname`, symlink, and `mkdir -p` behavior.

After bootstrap, the script initializes package identity and output-substitution metadata, then parses every command-line argument. The option parser accepts long and abbreviated standard options, normalizes `--enable-*` and `--with-*` names into shell variables, records unrecognized options, validates absolute directory arguments, and sets preliminary `build`, `host`, `target`, and `cross_compiling` state.

Source discovery then locates `srcdir` by checking the directory containing `configure` and `..` against `ac_unique_file`, validates that the working directory is sane, and snapshots precious environment variables (`build_alias`, `host_alias`, `target_alias`, `CPP`, `CPPFLAGS`, `CXXCPP`) for cache consistency. Help and version requests exit before the main body.

The main body begins by registering `config.h`, then handles libitm/GCC runtime options. It validates `--enable-version-specific-runtime-libs` and `--enable-generated-files-in-srcdir` as yes/no values and derives Automake conditionals `GENINSRC_TRUE/FALSE`.

Build, host, and target canonicalization uses `install-sh`, `config.guess`, and `config.sub` discovered from `srcdir`, `srcdir/..`, or `srcdir/../..`. A key GCC runtime note in this chunk explains that top-level target becomes this library's host, so `host` and `target` normally align for the runtime. The script sets `target_alias` and may derive `program_prefix` from the target alias.

Automake setup follows: install tool discovery, build environment sanity checks, silent-rule variables, `missing`, `install_sh`, `STRIP`, `MKDIR_P`, `AWK`, `SET_MAKE`, nested variable support, package macros, and tar variables. It rejects an `rm` implementation that cannot tolerate empty `rm -f`/`rm -rf` invocations unless `ACCEPT_INFERIOR_RM_PROGRAM=yes` is set.

Multilib and install-directory logic then computes `multi_basedir`, may change `cross_compiling` from `no` to `maybe` for non-default multilib directories, registers a `default-1` config command, normalizes `--with-toolexeclibdir`, and computes `toolexecdir` and `toolexeclibdir`. With version-specific runtime libs enabled, installation goes under `$(libdir)/gcc/$(target_alias)/$(gcc_version)$(MULTISUBDIR)`. For cross-host builds it can install under `$(exec_prefix)/$(target_alias)/lib` or the user-supplied tool exec library directory. Otherwise it defaults to `$(libdir)`, with `$CC -print-multi-os-directory` appended when not `.`.

Compiler discovery and validation is extensive. C compiler selection prefers `${host_alias}-gcc`, `gcc`, `${host_alias}-cc`, `cc`, and then `cl.exe`. It verifies executable creation, executable suffix, whether programs can run, object suffix, GNU C identity, `-g` support, and an ISO C89 mode. C, C++, and assembler dependency tracking modes are tested through Automake `depcomp`; fast dependency conditionals are enabled only when dependency tracking is active and the detected mode is `gcc3`. C++ discovery similarly searches prefixed and unprefixed common C++ compiler names and sets `GXX`/`CXXFLAGS`.

Tool discovery then locates `AR`, `NM`, `RANLIB`, `MAKEINFO`, and later libtool-specific `SED`, `GREP`, `EGREP`, `FGREP`, `LD`, `DUMPBIN`, `OBJDUMP`, `LLVM_CONFIG`, `STRIP`, and Darwin tools. Cross builds warn when unprefixed tools are used with a host-prefixed toolchain expectation.

Libtool setup begins around the middle of the chunk. It records libtool macro version `2.2.7a`, checks string-printing commands, robust `sed` and grep variants, GNU/non-GNU `ld`, BSD/MS-compatible `nm`, command-line length limits, shell features, reload flags, object dump tools, platform-specific dependency library recognition, and the C preprocessor sanity. It then probes Clang/GCC LTO archive plugin support, adjusts `AR` and `RANLIB` to include `--plugin` when supported, and constructs static archive commands.

The later part of the chunk builds the global symbol extraction pipeline used by libtool preload support. It compiles a small test object, extracts symbols through `NM`/`DUMPBIN`, generates C declarations and a preloaded-symbol table, and links a test program to verify the pipeline before accepting it.

The final visible flow handles `--enable-libtool-lock`, platform linker flags for HP-UX, IRIX, Linux/kFreeBSD/powerpc/s390/sparc multilib ABIs, SCO `-belf`, and Solaris 64-bit linker modes. On Darwin/Rhapsody it discovers `dsymutil`, `nmedit`, `lipo`, `otool`, and `otool64`, then probes `-single_module`, `-exported_symbols_list`, and `-force_load` support. The chunk ends after detecting ANSI C headers and entering the loop over common headers.

## State and Outputs

Important persistent or later-substituted state established in this chunk includes:

- `SHELL`, `CONFIG_SHELL`, `PATH_SEPARATOR`, `IFS`, `as_me`, `as_myself`, `as_echo`, `as_echo_n`, `as_ln_s`, `as_mkdir_p`, `as_tr_cpp`, and `as_tr_sh` for portable script execution.
- `PACKAGE_*`, `PACKAGE`, `VERSION`, `ac_default_prefix`, install directory variables, and `program_transform_name`.
- `build`, `host`, `target`, `build_cpu/vendor/os`, `host_cpu/vendor/os`, `target_cpu/vendor/os`, `target_alias`, `ac_tool_prefix`, and `cross_compiling`.
- `ac_config_headers` includes `config.h`; `ac_config_commands` includes `default-1` and `depfiles` by this chunk.
- `GENINSRC_TRUE/FALSE`, `AMDEP_TRUE/FALSE`, `am__fastdepCC_TRUE/FALSE`, `am__fastdepCXX_TRUE/FALSE`, `am__fastdepCCAS_TRUE/FALSE`, `BUILD_INFO_TRUE/FALSE`, and `SET_MAKE` are Automake conditional/substitution state.
- `multi_basedir`, `toolexecdir`, `toolexeclibdir`, and `multi_os_directory` define runtime library installation paths.
- `CC`, `CFLAGS`, `CPP`, `CXX`, `CXXFLAGS`, `CCAS`, `CCASFLAGS`, `EXEEXT`, `OBJEXT`, `GCC`, `GXX`, `CCDEPMODE`, `CXXDEPMODE`, and `CCASDEPMODE` define compiler behavior for the generated build.
- `AR`, `AR_FLAGS`, `NM`, `RANLIB`, `STRIP`, `LD`, `DUMPBIN`, `OBJDUMP`, `MAKEINFO`, `LLVM_CONFIG`, `LN_S`, `SED`, `GREP`, `EGREP`, and `FGREP` define external tool commands.
- Libtool state includes `with_gnu_ld`, `lt_cv_prog_gnu_ld`, `lt_cv_path_LD`, `lt_cv_path_NM`, `lt_cv_nm_interface`, `max_cmd_len`, `reload_cmds`, `deplibs_check_method`, `file_magic_cmd`, `plugin_option`, `old_archive_cmds`, `old_postinstall_cmds`, `lock_old_archive_extraction`, `global_symbol_pipe`, `global_symbol_to_cdecl`, and Darwin-specific `_lt_dar_*` variables.
- `confdefs.h` is created and populated with `PACKAGE_*`, `PACKAGE`, `VERSION`, and, by the end of this chunk, `STDC_HEADERS` if the ANSI C header checks pass. Additional `HAVE_*` common-header definitions start at the boundary and finish in the next chunk.

The script also creates and removes many temporary files: `config.log`, `confdefs.h`, `conftest.*`, `conftest.dir`, `conftest.make`, `confinc`, `confmf`, test archives such as `conftest.a`, and test dynamic libraries on Darwin. The trap registered in this chunk ensures temporary files and `config.log` diagnostics are handled on exit.

## Dependencies

This chunk depends on standard POSIX-ish shell utilities and GCC tree auxiliary scripts:

- Shell and core utilities: `sh`, optional `bash`/`ksh`/`sh5`, `sed`, `grep`, `egrep`/`grep -E`, `fgrep`/`grep -F`, `expr`, `basename`, `dirname`, `mkdir`, `rm`, `ln`, `cp`, `mv`, `sort`, `uniq`, `diff`, `tr`, `hostname`, `uname`, `pwd`, `ls`, `sleep`, and `cat`.
- GCC/Autotools helper files: `install-sh` or equivalent, `config.guess`, `config.sub`, `missing`, `depcomp`, and `ltmain.sh` from the source or parent directories.
- Build tools: C compiler, C++ compiler, assembler-through-CC, archiver, name lister, ranlib, strip, linker, objdump, make, and makeinfo.
- Platform-specific optional tools: `/usr/bin/file`, `getconf`, `sysctl`, `sysconfig`, `llvm-config`, `dumpbin`, `link -dump`, `dsymutil`, `nmedit`, `lipo`, `otool`, and `otool64`.
- Compiler-provided metadata commands: `$CC -print-multi-os-directory`, `$CC -print-prog-name`, and `$CC -print-file-name`.

The generated test programs rely on standard C headers and compiler/linker behavior. Runtime execution tests are skipped or interpreted differently when `cross_compiling=yes`.

## Risks and Edge Cases

- Because this is generated shell, variable quoting and command construction are highly sensitive. Several paths are validated or rejected, but user-supplied tool variables such as `CC`, `AR`, `RANLIB`, `LD`, and flags are intentionally executed as shell commands.
- Cache integrity is strict only for `ac_precious_vars` in this chunk. Changing cached precious environment variables causes a hard error requiring `make distclean` or cache removal.
- Cross-compilation state can be `maybe` before executable-run checks. Mis-specified `--host` or multilib state can cause a native build to be treated as cross or a cross build to attempt running target executables.
- Tool-prefix fallback can silently use unprefixed tools after warning. In cross builds, this risks mixing host and target binutils if the prefixed tools are incomplete.
- `toolexeclibdir` depends on `$CC -print-multi-os-directory` before all later target feature checks have run. A compiler wrapper or wrong multilib-adjusted `CC` can produce an incorrect install directory.
- The script aborts for unsafe source/build directory names and for old/broken `rm`, `sed`, `grep`, `ld`, or preprocessor behavior. This is intentional but can surprise unusual environments.
- LTO plugin discovery mutates `AR` and `RANLIB` by appending `--plugin` only if the tool advertises plugin support. A tool that supports plugins but has misleading help output may skip this optimization; a tool that accepts the option but fails later can break archive creation.
- Libtool symbol parsing depends on `NM`/`DUMPBIN` output shape. The script tests the pipeline, but obscure toolchains can still produce accepted output that later behaves incorrectly for C++ or visibility-heavy objects.
- Darwin-specific probes compile and link small dylibs/archives. Their results are sensitive to deployment target, linker version, and toolchain stderr behavior because non-empty stderr can cause a probe to be rejected.
- The line range ends while the common-header loop is open. `HAVE_SYS_TYPES_H`, `HAVE_SYS_STAT_H`, `HAVE_STDLIB_H`, `HAVE_STRING_H`, `HAVE_MEMORY_H`, `HAVE_STRINGS_H`, `HAVE_INTTYPES_H`, `HAVE_STDINT_H`, and `HAVE_UNISTD_H` definitions are visible as the intended loop targets, but their actual `confdefs.h` writes continue beyond this chunk.

## Unresolved Cross-Chunk References

- Substitution variables registered near the top but not assigned in this chunk include `ARCH_ARM_*`, `ARCH_X86_*`, `ARCH_X86_AVX_*`, `ARCH_FUTEX_*`, `HAVE_HWCAP_*`, `HWCAP_LDFLAGS`, `LIBITM_BUILD_VERSIONED_SHLIB_*`, `SECTION_LDFLAGS`, `OPT_LDFLAGS`, `XCFLAGS`, `XLDFLAGS`, `link_itm`, `config_path`, `libtool_VERSION`, and `get_gcc_base_ver`.
- Options listed in help but not implemented within this line range include the libitm-specific behavior for `--enable-linux-futex`, `--enable-tls`, `--enable-symvers`, `--disable-werror`, `--enable-cet`, maintainer mode, Darwin `@rpath`, shared/static libtool mode, PIC, and fast-install decisions.
- Final `config.status` generation, Makefile creation, libtool script generation, cache writing, and command substitutions are outside this chunk.
- The common-header detection loop starts at line 8954 and continues past line 8958; the loop body and resulting `HAVE_*` macros must be read in the next chunk.
- The saved `save_CFLAGS` state is set in this chunk for later restoration after configuration-specific flag tests, but restoration is outside the current range.
