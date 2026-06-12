# Chunk Research: chunk_ac0e2c15e984_0001

Source path: `sources/gcc/libiberty/configure`  
Line range: 1-9561

## Scope And Purpose

This chunk contains nearly all of the generated GNU Autoconf 2.69 `configure` script for GCC's `libiberty` library. It covers shell portability bootstrap, command-line option parsing, cache and log setup, compiler/tool discovery, host/build/target canonicalization, C feature probes, libiberty replacement-object selection, and the first large part of generated `config.status` creation. The file has 9659 lines total; this chunk ends while the generated `config.status` `CONFIG_FILE` substitution pipeline is still being written.

The script's public surface is the executable `configure` entry point. Its observable outputs include `config.log`, optional `config.cache` updates, `confdefs.h` during configuration, `xhost-mkfrag`, `Makefile`, `testsuite/Makefile`, `config.h`, and `config.status`. It also sets many Makefile substitution variables, especially `LIBOBJS`, `LTLIBOBJS`, `PICFLAG`, `CET_HOST_FLAGS`, `INSTALL_DEST`, `target_header_dir`, `host_makefile_frag`, `pexecute`, and tool variables such as `CC`, `CPP`, `AR`, `RANLIB`, `INSTALL`, `MAKEINFO`, and `PERL`.

## APIs And Entry Points

The top-level API is the shell command-line interface implemented by `configure`. It accepts standard Autoconf directory and control options plus libiberty/GCC-specific options listed in `ac_user_opts`: `--with-target-subdir`, `--with-build-subdir`, `--with-cross-host`, `--with-newlib`, `--enable-maintainer-mode`, `--enable-multilib`, `--enable-install-libiberty`, `--enable-largefile`, and `--enable-cet`.

Reusable generated shell helpers are defined early and reused throughout:

- `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, and `as_fn_arith` provide portable shell primitives.
- `as_fn_error` reports an error to stderr and optionally `config.log`, then exits.
- C probe helpers `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_try_run`, `ac_fn_c_try_link`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_header_preproc`, `ac_fn_c_compute_int`, `ac_fn_c_check_type`, `ac_fn_c_check_func`, and `ac_fn_c_check_decl` encapsulate temporary `conftest` generation and update cache variables.

The chunk also emits a second generated API: `config.status`. It writes a standalone shell script with options such as `--help`, `--version`, `--config`, `--debug`, `--recheck`, `--file`, `--header`, `--quiet`, and positional tags `config.h`, `Makefile`, `testsuite/Makefile`, and `default`.

## Control Flow

The script begins with M4sh shell normalization: it switches zsh into sh emulation, detects echo/printf behavior, determines `PATH_SEPARATOR`, normalizes `IFS`, finds its own path, strips hostile environment variables, sets locale variables to `C`, and optionally re-executes under `CONFIG_SHELL`. It then probes shell capabilities such as `expr`, `basename`, `dirname`, symlink support, and `mkdir -p`.

Initialization sets package metadata, `ac_unique_file=xmalloc.c`, default installation directories, default include snippets, substitution variables, recognized user options, and precious cache variables. Command-line parsing then walks every argument, supports abbreviated Autoconf options, assigns `--enable-*` and `--with-*` values, rejects invalid names, warns or errors on unrecognized options depending on `--enable-option-checking`, validates absolute directory arguments, and infers `cross_compiling=maybe` when `--host` is supplied without `--build`.

Autoconf setup locates `srcdir`, handles `--help`, initializes `config.log`, installs cleanup traps, loads optional site files, reads `config.cache`, and checks that precious variables have not changed incompatibly. The main body then:

1. Establishes C compile/preprocess/link command templates.
2. Computes `libiberty_topdir` from source/build/target subdir options and finds auxiliary scripts such as `install-sh`, `config.guess`, `config.sub`, and `move-if-change`.
3. Processes maintainer mode, `makeinfo`, and `perl`.
4. Canonicalizes build, host, and target triplets with `config.sub` and splits each into CPU/vendor/OS fields.
5. Finds `ar`, `ranlib`, and `CC`, preferring host-prefixed tools but falling back to unprefixed tools with cross-tool warnings.
6. Handles `--enable-multilib` and `--enable-install-libiberty`.
7. Verifies the C compiler, executable suffix, object suffix, GNU-compiler status, debug flag support, ISO C89 mode, preprocessor sanity, `grep`, and `egrep`.
8. Probes headers, feature-test macros, large-file settings, LTO plugin support for `ar`/`ranlib`, warning flags, `-c -o` support, `const`, `inline`, byte order, and config header generation.
9. Selects install program, host makefile fragments, PIC/shared-library behavior, sanitizer suppression, CET flags, Solaris hardware-capability flags, and emits `xhost-mkfrag`.
10. Performs libiberty-specific header/type/function/declaration/runtime probes and updates `confdefs.h` and `LIBOBJS`.
11. Writes the cache, normalizes `LIBOBJS` into Automake-style `${LIBOBJDIR}` substitutions, and starts writing `config.status`.

At line 9561, the script is inside the generated `config.status` body, specifically building the sed and awk pipeline that instantiates `CONFIG_FILES`. That pipeline has not yet finished in this chunk.

## State And Data

Important state variables include:

- Build identity: `build`, `host`, `target`, `*_alias`, `*_cpu`, `*_vendor`, `*_os`, `cross_compiling`, and `gcc_no_link`.
- Toolchain state: `CC`, `CFLAGS`, `CPP`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `AR`, `RANLIB`, `LLVM_CONFIG`, `AR_PLUGIN_OPTION`, `RANLIB_PLUGIN_OPTION`, `GCC`, `EXEEXT`, and `OBJEXT`.
- Generated substitutions: `ac_subst_vars`, `ac_subst_files`, `ac_config_headers`, `ac_config_files`, `ac_config_commands`, `DEFS`, `LIBOBJS`, and `LTLIBOBJS`.
- Libiberty build decisions: `funcs`, `checkfuncs`, `vars`, `setobjs`, `CHECK`, `target_header_dir`, `INSTALL_DEST`, `host_makefile_frag`, `PICFLAG`, `NOASANFLAG`, `CET_HOST_FLAGS`, `HWCAP_CFLAGS`, and `pexecute`.
- Cache variables: many `ac_cv_*`, `libiberty_cv_*`, `clang_cv_*`, and `acx_cv_*` values are read from or written to `config.cache`.
- Temporary files: `conftest.*`, `confdefs.h`, `confcache`, `temp-frag`, `xhost-mkfrag`, `conf$$*`, and `./confXXXXXX` config-status temp directories.

`LIBOBJS` is central mutable state. The script adds replacement objects when functions are missing, known broken, unsuitable for target-library builds, or known absent on specific hosts. Near the end of this chunk it rewrites entries such as `foo.o` or `foo.obj` into `${LIBOBJDIR}foo$U.$ac_objext` for `LIBOBJS` and `${LIBOBJDIR}foo$U.lo` for `LTLIBOBJS`.

`confdefs.h` is the accumulated C preprocessor state. The chunk appends macros such as `STDC_HEADERS`, `HAVE_*` headers/functions/declarations, `_FILE_OFFSET_BITS`, `_LARGE_FILES`, type fallbacks (`intptr_t`, `uintptr_t`, `ssize_t`, `pid_t`), `WORDS_BIGENDIAN`, `HAVE_MMAP`, `HAVE_X86_SHA1_HW_SUPPORT`, `STACK_DIRECTION`, and platform-specific declarations.

## Dependencies

External shell dependencies include POSIX-ish `sh`, `sed`, `expr`, `tr`, `grep`, `egrep` or `grep -E`, `awk`, `sort`, `diff`, `rm`, `mv`, `cp`, `mkdir`, `chmod`, `hostname` or `uname`, and possibly `mktemp`. The script defensively probes many of these rather than assuming modern behavior.

Repository-local dependencies include `install-sh` or `install.sh` or `shtool`, `config.guess`, `config.sub`, `move-if-change`, `config.in`, `Makefile.in`, `testsuite/Makefile.in`, and optional host fragments under `libiberty/config/` such as `mh-aix`, `mh-cxux7`, `mh-fbsd21`, `mh-openedition`, and `mh-windows`.

Toolchain dependencies include a C compiler and preprocessor, `ar`, `ranlib`, optional `llvm-config`, optional LTO plugin files (`LLVMgold.so`, `liblto_plugin.so`, `liblto_plugin-0.dll`, `cyglto_plugin-0.dll`), optional `makeinfo`, and optional `perl`.

The feature probes compile, link, and sometimes run generated C programs. Runtime probes are skipped, guessed, or forced in cross-compilation or `gcc_no_link` situations. Several checks depend on platform headers such as `sys/types.h`, `sys/mman.h`, `sys/wait.h`, `vfork.h`, `x86intrin.h`, and `cpuid.h`.

## Libiberty-Specific Behavior

The replacement-function list starts with common libc compatibility functions such as `asprintf`, `basename`, `bcmp`, `bcopy`, `bzero`, `getpagesize`, `mem*`, `mkstemps`, `snprintf`, `str*`, `vasprintf`, `vsnprintf`, `waitpid`, and `setproctitle`. The separate `checkfuncs` list records optional host capabilities such as `canonicalize_file_name`, `dup3`, resource functions, spawn functions, `strerror`, `strsignal`, system-info APIs, and wait variants.

Target-library builds with `with_target_subdir` avoid relying on normal link tests for some platforms. For `with_newlib=yes`, MinGW, DJGPP, and VxWorks-like targets, the script uses hard-coded knowledge to decide which replacement objects to add and which `HAVE_*` macros to define. Native or non-special builds use `ac_fn_c_check_func` loops to link-test each function and append missing functions to `LIBOBJS`.

Special runtime or semantic checks include alloca stack direction, Cray alloca hooks, working `fork`, working `vfork`, `_doprnt` fallback for `v*printf`, external variables `sys_errlist`, `sys_nerr`, `sys_siglist`, AIX `_system_configuration.physmem`, working `mmap`, and working `strncmp` near page boundaries. Failed `vfork` and `strncmp` semantic checks add replacement objects even if the symbols exist.

Platform selection sets `pexecute` to `pex-win32`, `pex-djgpp`, `pex-msdos`, or `pex-unix`, which determines which process-execution implementation the Makefile should build.

## Risks And Edge Cases

The script is generated and highly portability-driven. Small edits can break old shells, cross builds, or unusual host triplets. The shell quoting is deliberately complex around command echoing, cache generation, `config.status` emission, and sed/awk script construction.

Cross-compilation is a major risk area. Runtime checks for endianness, `fork`, `vfork`, stack direction, CET behavior, `mmap`, and `strncmp` are guessed, disabled, or converted to defaults under cross compilation. Incorrect cache presets can therefore change generated `config.h` and replacement-object selection.

`gcc_no_link=yes` disables link tests and forces `cross_compiling=yes`. Helper functions explicitly error if link tests are attempted after this state, so any new checks must respect that boundary.

Hard-coded platform knowledge for Newlib, MinGW, DJGPP, VxWorks, UWIN, VMS, Android, HP-UX, Darwin, Solaris, AIX, Cygwin, and CET-capable Linux means behavior depends on exact `host`/`target` patterns. Updating triplet matching can change ABI or replacement-library behavior.

The LTO plugin probing executes `${AR} --plugin ... rc` on a temporary archive and conditionally sets `AR_PLUGIN_OPTION` and `RANLIB_PLUGIN_OPTION`. Misdetecting plugin support can affect LTO archive compatibility.

The generated `config.status` machinery builds awk and sed programs using unusual delimiters and line splitting at 148 characters. Variables with embedded newlines are scrubbed from the cache, but values with shell metacharacters still rely on careful generated quoting.

This chunk contains two non-ASCII no-break-space characters in comments around the Darwin `sbrk` note. They are comments only, but byte-for-byte generated-file expectations may matter if regenerating from Autoconf.

## Unresolved Cross-Chunk References

The chunk ends at line 9561 while writing the `CONFIG_FILE` processing section of `config.status`. The following logic is unresolved in the next line range:

- Completion of the `CONFIG_FILE` instantiation pipeline after `eval sed "$ac_sed_extra" "$ac_file_inputs" | ...`.
- The `CONFIG_HEADER` output path that applies `defines.awk` to `config.in`.
- The `CONFIG_COMMANDS` handling for the `default` command, likely including multilib or Makefile fragment post-processing.
- Final `config.status` execution, cleanup, error handling for `ac_write_fail`, final `chmod`/invocation behavior, and any concluding diagnostics.

The file-level merged report should connect this chunk's `ac_config_files="$ac_config_files Makefile testsuite/Makefile"` and `ac_config_headers="$ac_config_headers config.h:config.in"` state to the remaining `config.status` code after this chunk.
