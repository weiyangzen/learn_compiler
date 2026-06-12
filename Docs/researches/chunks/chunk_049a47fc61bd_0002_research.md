# Chunk Research: chunk_049a47fc61bd_0002

Source path: `sources/gcc/libgo/configure`  
Line range: 9147-17485

## Scope And Purpose

This chunk covers the late libtool setup for `libgo/configure`, the Go-language libtool tag setup, and the first half of libgo-specific platform probing before the generated `config.status` body starts. It begins inside the generic C libtool shared-library/linker configuration, computes dynamic-linker and hardcoding behavior, probes `dlopen` and strip support, reports shared/static library choices, then switches to Go test sources and repeats analogous libtool decisions for `gccgo`.

The second major section configures libgo install paths, optional libffi/libatomic usage, `GOOS`/`GOARCH`, split-stack and linker capabilities, OS libraries, pthreads, headers, functions, types, endianness, unwind support, assembler features, and static-link support. The final visible section starts emitting `config.status`, including target registration and extensive variable quoting for libtool and Go-tag substitution.

## APIs And Generated Interfaces

The chunk exports or prepares libtool configuration state for both the default C tag and the Go tag:

- Shared-library command variables: `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `module_expsym_cmds`, and their `_GO` counterparts.
- Static/archive variables: `old_archive_cmds_GO`, `old_archive_from_new_cmds`, `old_archive_from_new_cmds_GO`, `whole_archive_flag_spec`, and `whole_archive_flag_spec_GO`.
- Linker and runtime-path variables: `allow_undefined_flag`, `no_undefined_flag`, `export_dynamic_flag_spec`, `hardcode_libdir_flag_spec`, `hardcode_action`, `runpath_var`, `shlibpath_var`, `library_names_spec`, `soname_spec`, and matching `_GO` variables where libtool keeps a tagged value.
- Build-mode decisions: `can_build_shared`, `enable_shared`, `enable_static`, `enable_fast_install`, `enable_dlopen`, `enable_dlopen_self`, `enable_dlopen_self_static`, `striplib`, and `old_striplib`.

It writes preprocessor definitions into `confdefs.h`, including:

- `USE_LIBFFI` when libffi support is enabled.
- `USING_SPLIT_STACK` when C compilation and mixed split/non-split linking both work.
- `LINKER_SUPPORTS_SPLIT_STACK` when `$GOC -Wl,--help` advertises split-stack adjustment support.
- `WORDS_BIGENDIAN` or `AC_APPLE_UNIVERSAL_BUILD` from the endianness probe.
- `HAVE_GETIPINFO`, `HAVE_*` header/function/type macros, `HAVE_STRUCT_DIRENT_D_TYPE`, `HAVE_LOFF_T`, `HAVE_OFF64_T`, `HAVE_STRUCT_EXCEPTION`, `SETCONTEXT_CLOBBERS_TLS`, `EH_FRAME_FLAGS`, `HAVE_AS_COMDAT_GAS`, `HAVE_AS_X86_PCREL`, `HAVE_AS_X86_64_UNWIND_SECTION_TYPE`, and `HAVE_AS_X86_AES`.

It sets Automake conditional substitutions:

- `ENABLE_DARWIN_AT_RPATH_TRUE/FALSE`.
- `USE_LIBFFI_TRUE/FALSE`.
- OS-family conditionals such as `LIBGO_IS_DARWIN`, `LIBGO_IS_LINUX`, `LIBGO_IS_BSD`, `LIBGO_IS_HURD`, and others.
- `LIBGO_IS_X86_TRUE/FALSE`, `USING_SPLIT_STACK_TRUE/FALSE`, `GOC_IS_LLGO_TRUE/FALSE`, `HAVE_SYS_MMAN_H_TRUE/FALSE`, `HAVE_STRERROR_R_TRUE/FALSE`, `HAVE_WAIT4_TRUE/FALSE`, `HAVE_STAT_TIMESPEC_TRUE/FALSE`, and `HAVE_STATIC_LINK_TRUE/FALSE`.

It registers generated outputs and commands:

- `ac_config_commands` gains `libtool` and `default`.
- `ac_config_files` gains `Makefile`, `testsuite/Makefile`, and `testsuite/libgo-test-support.exp`.
- `CONFIG_STATUS` defaults to `./config.status` and is emitted as an executable Autoconf 2.69 script.

## Control Flow

The opening libtool branch decides whether to use the GNU ld interface. It first adjusts `with_gnu_ld` for special hosts, then either follows a GNU-ld case tree or a native-linker case tree. Each branch assigns platform-specific shared-library commands, rpath behavior, symbol export handling, library naming behavior, and hardcoding behavior. The case matrix covers AIX, AmigaOS, BeOS, Cygwin/MinGW, Darwin, GNU/Linux, NetBSD, Solaris, SCO/System V, HP-UX, IRIX, OpenBSD, OS/2, and other legacy systems.

After shared-library command selection, the script checks whether `-lc` must be explicitly added to archive commands. It compiles a simple test, runs the configured archive command in verbose mode, greps for ` -lc `, caches the result, and restores temporary variables.

The dynamic-linker block first derives `sys_lib_search_path_spec` from `$CC -print-search-dirs` for GCC, normalizing path separators, multilib directories, and duplicate paths. It initializes default naming and dynamic-loader variables, then applies a large `host_os` case tree to set `version_type`, `library_names_spec`, `soname_spec`, `shlibpath_var`, default loader search paths, postinstall commands, and `hardcode_into_libs`. Linux-like systems additionally probe whether `LD_LIBRARY_PATH` overrides `RUNPATH` and append `/etc/ld.so.conf` contents to `sys_lib_dlsearch_path_spec`.

The hardcoding block reduces the earlier platform state to `hardcode_action`: `relink`, `immediate`, or `unsupported`. That decision can force `enable_fast_install=no` or make fast install needless.

The `dlopen` block runs only when `enable_dlopen=yes`. It selects host-specific APIs (`load_add_on`, `LoadLibrary`, `dlopen`, `dyld`, `shl_load`, or `dld_link`) and libraries (`-ldl`, `-ldld`, `-lsvld`) through function and library probes. When `dlopen` is selected, it builds and may run a test program that calls `dlopen(0, ...)` and probes for `fnord` or `_fnord`; a second run repeats the test with the static flag if self-dlopen works.

The strip block recognizes GNU strip and Darwin strip modes. The library-build reporting block then reconciles `can_build_shared`, `enable_shared`, and `enable_static`, with AIX-specific adjustments.

The script next restores C compiler variables, switches `ac_ext` to `go`, uses `GOC` or `gccgo` as the Go compiler, and initializes Go libtool test code. It saves compile/link boilerplate, sets `GCC=yes` for gccgo-style behavior, derives `cc_basename`, and sets `archive_cmds_need_lc_GO=no`.

The Go libtool tag repeats compiler capability checks: no-builtin flags, `-fno-rtti -fno-exceptions`, PIC flag selection and validation, static flag validation, `-c -o` support, and hard-link locking fallback. It then repeats the shared-library/linker matrix with `_GO` variables, checks explicit `-lc` need for Go archive commands, computes `hardcode_action_GO`, and restores the original C compiler state.

Libgo-specific configuration follows. It selects `AWK`, enables `WERROR` for GCC unless disabled, parses version-specific runtime-library and toolexeclibdir options, and computes `glibgo_toolexecdir`/`glibgo_toolexeclibdir` using cross-host state and `$GOC -print-multi-os-directory`.

Optional library sections process `--with-libffi` and `--with-libatomic`, setting convenience-library paths or disabling them. The host triple is mapped to `GOOS`, OS conditionals are set, and unknown hosts are fatal. The host triple is also mapped to `GOARCH`, with compile-time probes for x86 width/x32, MIPS ABI and endianness, PPC64 endianness, RISC-V width, S390 width, and SPARC width. Unknown architecture mapping is fatal.

Runtime/platform probes then set syscall source-file variables, OS-specific C flags, Solaris hardware-capability assembler flags, Solaris x86 linker flags, split-stack flags, llgo detection, math and socket libraries, pthread flags/libs, context/time libraries, byte order, unwind IP-info support, headers, functions, directory support, Linux syscalls, file-offset types, long-double math functions, semaphore timed wait, matherr, x86 compiler flags, epoll layout constants, stat timestamp style, `struct exception`, setcontext/TLS behavior, `.eh_frame` flags, assembler feature macros, and static-link support.

The final visible control flow writes `confcache`, updates `$cache_file` if needed, registers config files and commands, normalizes `LIBOBJS`/`LTLIBOBJS`, validates that all Automake conditionals were defined, then starts writing `config.status`. The emitted `config.status` includes shell initialization, helper functions, argument parsing, target dispatch for `config.h`, `depfiles`, `libtool`, `Makefile`, testsuite files, and default commands, plus the beginning of init commands and libtool variable quoting.

## State And Data Flow

The chunk mutates many global configure variables. Important incoming state includes `host`, `host_os`, `host_cpu`, `host_vendor`, `target`, `target_os`, `build`, `with_gnu_ld`, `GCC`, `CC`, `GOC`, `LD`, `NM`, `STRIP`, `RANLIB`, `AR`, `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `enable_shared`, `enable_static`, `enable_fast_install`, `enable_dlopen`, `pic_mode`, `cache_file`, `srcdir`, `with_cross_host`, `with_multisubdir`, and Autoconf helper functions.

State is frequently saved and restored around probes:

- `LDFLAGS`, `CFLAGS`, `CPPFLAGS`, and `LIBS` are temporarily extended for compile/link tests.
- `CC`, `GCC`, and `ac_ext` switch between C and Go-tag contexts, then return to C.
- `allow_undefined_flag` and `allow_undefined_flag_GO` are temporarily cleared during verbose archive-command tests.
- `libdir` is temporarily set to `/foo` for Linux `RUNPATH` detection.
- `CFLAGS`/`LIBS` are temporarily replaced with pthread flags when probing `sem_timedwait` and setcontext/TLS behavior.

Generated files and temporary files include `conftest.*`, `conftest1.c`, `conftest2.c`, `conftest.s`, `confcache`, `$cache_file`, `confdefs.h`, `config.log`, and `config.status`. The script also creates and removes temporary directories for `-c -o` tests and symlink/copy fallback detection.

The libtool data flow is cumulative. Early platform cases fill command strings and hardcoding flags; later generic logic consumes those flags to derive `archive_cmds_need_lc`, dynamic-linker behavior, `hardcode_action`, fast-install policy, and finally quoted values embedded into `config.status` for libtool script generation. The Go tag mirrors this with `_GO` variables but still shares some global settings such as `runpath_var`, `shlibpath_overrides_runpath`, and `can_build_shared`.

The libgo platform data flow starts from canonical triples and compile probes, derives `GOOS`, `GOARCH`, OS/architecture conditionals, feature macros in `confdefs.h`, and substitution variables consumed by `Makefile.in`, testsuite templates, libgo runtime source selection, and generated `config.h`.

## Dependencies

The chunk depends on standard Autoconf shell helpers and configured tool variables: `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_check_func`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_member`, `ac_fn_c_check_type`, `ac_fn_c_compute_int`, `as_fn_error`, `as_fn_append`, `as_fn_arith`, `$as_echo`, and `$as_tr_sh`/`$as_tr_cpp`.

External command dependencies include `sed`, `awk`, `grep`, `egrep`, `sort`, `uniq`, `diff`, `dump`, `objdump`, `strings`, `expr`, `tr`, `ln`, `mkdir`, `chmod`, `mv`, `cat`, `rm`, `basename`, `dirname`, `hostname`, `uname`, the configured C compiler, the Go compiler (`$GOC`/`gccgo`), linker, assembler, archiver, `nm`, `strip`, and platform tools such as `ldconfig`, `cygpath`, `dump`, `lipo`/`otool` variables, or OS-specific import/export utilities when relevant.

File and directory dependencies visible in this chunk include:

- `${srcdir}/go/syscall/libcall_${GOOS}.go`, `${srcdir}/go/syscall/libcall_${GOOS}_${GOARCH}.go`, `${srcdir}/go/syscall/syscall_${GOOS}.go`, and `${srcdir}/go/syscall/syscall_${GOOS}_${GOARCH}.go` for source selection.
- `../libffi/libffi_convenience.la` and libffi include directories when libffi is enabled.
- `../libatomic/libatomic_convenience.la` and `../libatomic/.libs` for libatomic and RISC-V pthread probing.
- `/etc/ld.so.conf` on Linux-like hosts for runtime loader search paths.
- Host headers such as `sys/epoll.h`, `sys/socket.h`, `ucontext.h`, `pthread.h`, many Linux networking headers, and directory headers.
- Template outputs `Makefile`, `testsuite/Makefile`, and `testsuite/libgo-test-support.exp`.

## Risks And Edge Cases

The platform case matrices are dense and order-sensitive. Many branches rely on historical host patterns, linker versions, compiler basenames, and architecture-specific quirks. A small change to `host_os`, `cc_basename`, `with_gnu_ld`, or `GCC` can select a completely different link recipe.

The Go libtool tag mostly duplicates the C libtool logic but is not perfectly isolated. Variables such as `runpath_var`, `shlibpath_overrides_runpath`, `can_build_shared`, `libext`, and `shrext_cmds` can be shared or overwritten across tag setup, so incorrect ordering can affect both C and Go outputs.

Several probes execute generated programs unless cross-compiling: `dlopen` self-tests, endianness, and setcontext/TLS behavior. Cross-compiling uses guesses or conservative defaults for some of these paths, which can differ from the target runtime.

The Linux `/etc/ld.so.conf` parser runs shell commands from awk-controlled include expansion and simplifies entries with sed. It is suitable for normal system config files but fragile for unusual include patterns, quoting, or distribution-specific syntax.

The setcontext/TLS probe creates a pthread, uses `getcontext`, `makecontext`, and `setcontext`, and exits based on a TLS variable. It has target-specific cross-compiling guesses for 64-bit Solaris x86, but native failures can reflect runtime environment restrictions rather than a simple libc property.

Assembler feature probes are broad and mostly warning/error-grep based. Toolchains that emit localized diagnostics, unusual warnings, or accept-but-ignore syntax may be misdetected.

Many feature checks append libraries directly to `LIBS` when found, such as `-lucontext`, `-lrt`, `-lsocket`, `-lnsl`, and `-lsendfile`. The order of these checks matters for later link tests and final substitution.

The cache-writing code discards cache variables containing newlines and updates `$cache_file` atomically only when possible. Unusual cached values can be warned about and unset, changing subsequent rechecks.

The `config.status` generation embeds many configure-time variables after layered shell, sed, and double-eval quoting. The logic is designed for Autoconf inputs, but paths or variable values containing unusual quotes, backslashes, newlines, or shell metacharacters remain a high-complexity area.

The requested range ends while `config.status` is still being emitted. The actual file/template instantiation loops, libtool command body, default command body, and final execution/cleanup are later in the source file.

## Unresolved Cross-Chunk References

The chunk begins in the middle of libtool setup. Earlier initialization of compiler, linker, symbol-pipe, archive, reload, PIC, Darwin, and Autoconf helper variables is outside this range.

The main Autoconf helper functions used by compile/link/run/header/type probes are defined before line 9147. This chunk emits some helper definitions into `config.status`, but those are for the generated script, not the currently running configure logic.

The `enable_darwin_at_rpath`, `_lt_dar_*`, `lt_cv_ld_force_load`, `lt_prog_compiler_*`, `global_symbol_pipe`, `macro_version`, and many libtool substitution variables are consumed here but primarily established earlier.

The semantic consumers of `GOOS`, `GOARCH`, `GO_LIBCALL_*`, `GO_SYSCALL_*`, `OSCFLAGS`, `SPLIT_STACK`, `GO_SPLIT_STACK`, `NET_LIBS`, `PTHREAD_CFLAGS`, `PTHREAD_LIBS`, `SIZEOF_STRUCT_EPOLL_EVENT`, and generated `HAVE_*` macros are in `Makefile.in`, `config.h` users, libgo runtime sources, and testsuite templates outside this chunk.

Architecture lists in comments reference other files that must be kept in sync when adding a new Go architecture: `libgo/go/go/build/syslist.go`, `goarch.sh`, `gcc/testsuite/go.test/go-test.exp`, `libgo/go/cmd/cgo/main.go`, `libgo/match.sh`, `libgo/testsuite/gotest`, and multiple runtime/syscall Go files.

The emitted `config.status` body continues beyond line 17485, so the exact substitution loops, generated libtool script body, output-file writes, and final invocation behavior are not fully visible in this chunk.
