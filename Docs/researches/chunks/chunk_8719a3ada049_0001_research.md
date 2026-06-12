# Chunk Research: chunk_8719a3ada049_0001

Source path: `sources/gcc/libgo/configure`
Line range: 1-9146

## Scope and Role

This chunk is the opening half of the generated `configure` script for GCC's `libgo` runtime. It covers Autoconf/M4sh bootstrap, command-line option parsing, source/build directory discovery, config logging and cache setup, canonical build/host/target detection, Automake setup, C and Go compiler discovery, dependency tracking, maintainer mode, and the beginning of Libtool configuration through the C compiler shared-library capability probe.

The visible range is mostly generated Autoconf 2.69, Automake, and Libtool 2.2.7a machinery. It declares many libgo-specific output substitutions near the top, but most libgo-specific OS/architecture/library feature decisions occur after line 9146.

## Visible APIs and Entry Points

- The script itself is the top-level configure entry point invoked by `/bin/sh` or a better shell selected through `CONFIG_SHELL`.
- M4sh helper functions defined here include `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error`.
- Autoconf C-test helpers defined here include `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_cpp`, `ac_fn_c_try_run`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_func`, `ac_fn_c_check_member`, `ac_fn_c_check_type`, and `ac_fn_c_compute_int`.
- Libtool helper state and functions begin in this chunk, including `func_fallback_echo`, `func_echo_all`, global symbol pipe construction, and compiler flag probes for PIC/static/shared-library support.
- User-facing options parsed or documented in this chunk include `--enable-multilib`, `--enable-silent-rules`, `--enable-dependency-tracking`, `--enable-maintainer-mode`, `--enable-shared`, `--enable-static`, `--enable-fast-install`, `--disable-libtool-lock`, `--disable-werror`, `--enable-version-specific-runtime-libs`, `--with-toolexeclibdir`, `--without-libffi`, `--without-libatomic`, and `--with-system-libunwind`.
- Tool variables discovered or initialized here include `CC`, `GOC`, `GOFLAGS`, `CCAS`, `CCASFLAGS`, `STRIP`, `MKDIR_P`, `AWK`, `SED`, `GREP`, `EGREP`, `FGREP`, `LD`, `RANLIB`, `OBJCOPY`, `OBJDUMP`, `AR`, `NM`, `DUMPBIN`, `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, `OTOOL64`, and `CPP`.

## Core State

- Package identity is initialized as `PACKAGE_NAME=package-unused`, `PACKAGE_TARNAME=libgo`, `PACKAGE_VERSION=version-unused`, with `ac_unique_file=Makefile.am`.
- `ac_subst_vars` declares the output substitution surface for later `config.status` generation. This includes generic build variables plus libgo-specific variables such as `GOOS`, `GOARCH`, `ALLGOOS`, `ALLGOARCH`, `GO_LIBCALL_*`, `GO_SYSCALL_*`, `SPLIT_STACK`, `GO_SPLIT_STACK`, `LIBFFI`, `LIBATOMIC`, `PTHREAD_LIBS`, `NET_LIBS`, and OS conditionals like `LIBGO_IS_LINUX_TRUE/FALSE`.
- `ac_user_opts` records the accepted option names. Unknown options are either warned or fatal depending on `--enable-option-checking`.
- `ac_precious_vars` in this visible range preserves `build_alias`, `host_alias`, `target_alias`, `CPP`, and `CPPFLAGS` for environment/cache consistency checks.
- `cross_compiling` is initialized as `no`, may become `maybe` from `--host` or multilib state, and is resolved by attempting to run a compiled C test program.
- Build identity is canonicalized through `config.guess` and `config.sub`, then split into `build_cpu/vendor/os`, `host_cpu/vendor/os`, and `target_cpu/vendor/os`.
- Automake state includes `AM_DEFAULT_VERBOSITY`, `AM_V`, `AM_DEFAULT_V`, `DEPDIR`, `AMDEP_TRUE/FALSE`, `CCDEPMODE`, `CCASDEPMODE`, and fast dependency conditionals.
- Libtool state initialized before line 9146 includes `macro_version=2.2.7a`, `macro_revision=1.3134`, `enable_dlopen=yes`, `enable_win32_dll=no`, `enable_shared`, `enable_static`, `pic_mode`, `enable_fast_install`, `need_locks`, `max_cmd_len`, `global_symbol_pipe`, `lt_prog_compiler_wl`, `lt_prog_compiler_pic`, and `lt_prog_compiler_static`.

## Control Flow

- Startup first normalizes the shell environment: Bourne compatibility, echo/printf behavior, `PATH_SEPARATOR`, `IFS`, script self-location, unsafe environment variables, locale, `CDPATH`, and possible re-exec through `CONFIG_SHELL`.
- Command-line parsing handles short and long Autoconf options, installation directory variables, package-specific `--enable-*` and `--with-*` options, environment assignments, old host-alias positional arguments, and unknown-option policy.
- The script validates installation directories, determines the working directory, locates `srcdir`, verifies `Makefile.am`, records precious environment variables, and can emit help/version output before doing tests.
- `config.log` is opened early. A trap records cache variables, output variables, `confdefs.h`, signal state, and exit status before removing temporary `conftest*`, `confdefs*`, and configured clean files.
- Site and cache files are loaded after `confdefs.h` gets package defines. Cache values are checked against current precious environment values to avoid stale incompatible configuration results.
- Multilib defaults to enabled. `multi_basedir` is derived from `srcdir`, `with_target_subdir`, and `with_multisrctop`; `cross_compiling` may be set to `maybe` for non-default multilib subdirectories.
- Auxiliary scripts are located in `srcdir`, `srcdir/..`, or `srcdir/../..`; `config.sub` is tested before canonicalizing build, host, and target triples.
- Automake probes installation helpers, `strip`, thread-safe `mkdir -p`, `awk`, `make` behavior, nested variables, dependency include syntax, dependency-tracking mode, and maintainer mode.
- C compiler selection searches prefixed and unprefixed `gcc`, `cc`, and `cl.exe`, then verifies the compiler can build and run executables, computes `EXEEXT` and `OBJEXT`, detects GNU C, default `CFLAGS`, ISO C89 flags, and `-c -o` behavior.
- Go compiler selection switches `ac_ext` to `go`, sets compile/link commands using `GOC`, searches for prefixed and unprefixed `gccgo`, logs its version, then restores C test state and sets `GOFLAGS="-g -O2"`.
- Libtool setup discovers robust `sed`/`grep`, linker, archiver, symbol lister, object dumper, and Darwin tools; computes maximum command length and dependency-library recognition strategy; checks symbol extraction through `nm`/`dumpbin`; and starts compiler feature probes for no-builtin flags, PIC flags, static flags, `-c -o`, hard-link locking, and shared-library linker support.
- The chunk ends immediately after initializing shared-library support variables and `export_symbols_cmds`, before the host-specific shared-library command matrix is populated.

## Dependencies

- The script depends on POSIX-ish shell behavior but contains extensive compatibility fallbacks for older Bourne shells, zsh, ksh, Solaris utilities, MSYS, DJGPP, and other platform-specific quirks.
- It depends on standard build tools discovered from `PATH`: `hostname`, `uname`, `sed`, `grep`, `egrep`, `fgrep`, `awk`, `make`, `mkdir`, `install-sh`/`install.sh`/`shtool`, `config.guess`, `config.sub`, compilers, linkers, archivers, symbol tools, and Darwin binary tools when relevant.
- C compiler tests use generated `conftest.c`, `confdefs.h`, `CPPFLAGS`, `CFLAGS`, `LDFLAGS`, and `LIBS`, and write diagnostics through file descriptor 5 into `config.log`.
- Go compiler tests depend on `gccgo` or a user-supplied `GOC`, but this visible range only finds and versions the tool; deeper Go feature probes are later.
- Libtool logic depends on platform triples from `host_os`, `host_cpu`, `build_os`, `GCC`, `cc_basename`, `LD`, `NM`, `AR`, `RANLIB`, `OBJDUMP`, `MAGIC_CMD`, `FILE`, and compiler/linker behavior.
- Later `config.status` output depends on `ac_config_headers=config.h`, `ac_config_commands` entries such as `default-1` and `depfiles`, and the full `ac_subst_vars` list populated across later chunks.

## Risks and Invariants

- This is generated code; manual edits are risky because ordering matters. Autoconf and Libtool macros intentionally share global variables such as `ac_ext`, `ac_compile`, `ac_link`, `LIBS`, `CFLAGS`, `LDFLAGS`, `IFS`, and `cross_compiling`.
- Shell quoting is a core invariant. Many paths are quoted, but generated sections still rely on `eval`, sed-escaped values, and temporary files. Unusual source/build paths can break older toolchains, and Libtool explicitly warns about whitespace in `pwd`.
- Cache consistency is strict for precious variables. Reusing a cache with changed `CPP` or `CPPFLAGS` can abort configuration.
- Cross compilation is sensitive: if `--host` is omitted but compiled test programs cannot run, configure errors; if multilib sets `cross_compiling=maybe`, later runtime probes must avoid unsafe execution.
- Tool fallback can silently select unprefixed tools during cross builds and only warn once via `ac_tool_warned`. This can lead to host tools being used for target artifacts if the prefixed toolchain is incomplete.
- Dependency tracking probes execute compiler and make fragments in temporary directories. Broken depmodes or warning-only compilers can yield false positives or disable fast dependency tracking.
- The visible Go compiler search contains a suspicious generated assignment at line 4527: `ac_cv_prog_GOC="$ac_tool_prefix}gccgo"` has a mismatched brace. This branch is only reached in a fallback prefixed-compiler search, but if exercised it could produce an invalid `GOC`.
- Libtool shared/static/PIC decisions are highly platform-specific. A failed PIC probe clears `lt_prog_compiler_pic` and sets `lt_prog_compiler_can_build_shared=no`; a failed static probe clears `lt_prog_compiler_static`.
- The chunk ends mid-Libtool flow after shared-library probe initialization, so state such as `archive_cmds`, `archive_expsym_cmds`, `allow_undefined_flag`, and `runpath_var` is deliberately incomplete here.

## Unresolved Cross-Chunk References

- The host-specific Libtool shared-library support matrix starts after line 9146. Variables initialized at the end of this chunk are not meaningful until that later case logic fills in linker commands and policies.
- Libgo-specific configuration variables declared in `ac_subst_vars` are mostly not assigned in this range. `GOOS`, `GOARCH`, OS conditionals, syscall/libcall file selections, split-stack state, libffi/libatomic choices, pthread/network/math libraries, and static-link tests require later chunks.
- `--disable-werror`, `--enable-version-specific-runtime-libs`, `--with-toolexeclibdir`, `--without-libffi`, `--without-libatomic`, and `--with-system-libunwind` are accepted/documented here but their main behavior is after this range.
- `config.status` generation, Makefile/config header substitution, and final validation of conditional variables are outside this chunk.
- C header/function/member/type probes are defined here as reusable helpers, but most project-specific calls using them occur later.
- The report cannot determine the final values of `LIBTOOL`, `enable_shared`, `enable_static`, `CPP`, `GOOS`, or `GOARCH` from this range alone because later logic may override or complete them.
