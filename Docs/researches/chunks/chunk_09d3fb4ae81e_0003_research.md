# Chunk Research: chunk_09d3fb4ae81e_0003

Source: `sources/gcc/libgm2/configure`  
Line range: 17538-25912

## Scope

This chunk covers the tail of generated `configure` logic for `libgm2`. It finishes C++ libtool capability detection, restores C compiler state, probes target C library and math library features needed by the Modula-2 runtime, decides which Modula-2 runtime library families to build, updates configure cache state, and emits/runs `config.status` to instantiate `config.h`, Makefiles, dependency fragments, and the generated `libtool` script.

## APIs and Outputs

- Writes preprocessor feature macros to `confdefs.h`, later transformed into `config.h`, including structure availability (`HAVE_STRUCT_TIMEZONE`, `HAVE_STRUCT_STAT`, `HAVE_STRUCT_TIMESPEC`, `HAVE_STRUCT_TIMEVAL`, `HAVE_STRUCT_TM`), `HAVE_TM_TM_GMTOFF`, libc function macros, libm function macros, and `HAVE_DECL_GETENV`.
- Registers `libtool` as a config command through `ac_config_commands="$ac_config_commands libtool"`.
- Populates Automake conditionals for `ENABLE_DARWIN_AT_RPATH`, `BUILD_PIMLIB`, `BUILD_ISOLIB`, `BUILD_CORLIB`, `BUILD_LOGLIB`, `TARGET_DARWIN`, and `am__EXEEXT`.
- Adds output files to `ac_config_files`: top-level `Makefile` plus `libm2min/Makefile`, `libm2pim/Makefile`, `libm2iso/Makefile`, `libm2cor/Makefile`, and `libm2log/Makefile`.
- Creates `confcache`, conditionally updates `$cache_file`, creates `$CONFIG_STATUS` (default `./config.status`), and, unless `no_create=yes`, invokes `$SHELL $CONFIG_STATUS`.
- Generated `config.status` supports standard Autoconf options (`--help`, `--version`, `--config`, `--debug`, `--recheck`, `--file`, `--header`, quiet/silent mode) and targets for `config.h`, `default-1`, `depfiles`, `libtool`, and all configured Makefiles.
- Generated `libtool` output includes the default C tag and appends a `CXX` tag config with variables such as `LD`, `CC`, `pic_flag`, `archive_cmds`, `allow_undefined_flag`, hardcode path settings, dependency lists, and compiler search paths.

## Control Flow

- Lines 17538-17668 finish C++ PIC/static/`-c -o` tests by compiling/linking temporary `conftest` programs, comparing warnings against libtool boilerplate, and setting `lt_cv_prog_compiler_pic_works_CXX`, `lt_prog_compiler_can_build_shared_CXX`, `lt_cv_prog_compiler_static_works_CXX`, and `lt_cv_prog_compiler_c_o_CXX`.
- Lines 17672-17738 repeat the C++ `-c -o` probe, then test hard-link based locking if the compiler lacks `-c -o` support and `need_locks` was not disabled.
- Lines 17739-18633 compute C++ dynamic-linker and shared-library behavior from `host_os`, with large platform cases for AIX, Darwin, Windows-like hosts, FreeBSD, HP-UX, Linux/uClinux, NetBSD, OpenBSD, Solaris, SysV, VxWorks, and others. The result controls `can_build_shared`, relink variables, `hardcode_action_CXX`, and possibly `enable_fast_install`.
- Lines 18643-18658 restore saved C compiler/linker state after C++ libtool probing, then reset `ac_ext`, `ac_compile`, and `ac_link` for C.
- Lines 18704-18780 check common C types and start the `struct tm.tm_gmtoff` field test. If the field compiles, this chunk defines `HAVE_TM_TM_GMTOFF`.
- Lines 18800-19380 rediscover or validate the C compiler (`${ac_tool_prefix}gcc`, `gcc`, `${ac_tool_prefix}cc`, `cc`, `cl.exe`), print compiler version information, detect whether it is GNU C, assign default `CFLAGS`, check for C89 mode, and possibly wrap `CC` with Automake's `compile` helper if `-c -o` is not supported.
- Lines 19421-22667 perform repeated target libc probes. In link-capable builds, each probe temporarily prepends `-lc` to `LIBS`, links a small test referencing the symbol, sets `ac_cv_lib_c_<name>`, restores `LIBS`, and defines or undefines the corresponding `HAVE_*` macro. In `gcc_no_link=yes` builds, the code instead consults cached `ac_cv_lib_c_*` or `ac_cv_func_*` variables.
- Lines 22668-22931 repeat the same pattern for selected libm symbols in `-lm`: `exp10`, `exp10f`, `exp10l`, `signbit`, `signbitf`, and `signbitl`.
- Lines 22934-23163 check declaration of `getenv`, classify host and target OS triplets, decide whether to build full or minimal Modula-2 runtime library sets, emit conditional substitutions, set GCC version path formatting behavior, and announce that libgm2 has been configured.
- Lines 23165-23338 write and update the configure cache, normalize `prefix`/`exec_prefix`, transform `LIBOBJS`/`LTLIBOBJS`, validate required Automake conditionals, and prepare to create `config.status`.
- Lines 23339-24380 emit the opening of `config.status`: shell portability helpers, argument parsing, log initialization, initialization variables, and quoting machinery for libtool configuration values.
- Lines 24357-24899 set up AWK/sed machinery for `CONFIG_FILES` and `CONFIG_HEADERS`, perform template substitutions, create output directories, write files atomically through temporary outputs, and stamp generated headers.
- Lines 24908-25009 execute special config commands for multilib (`default-1`) and dependency fragments (`depfiles`).
- Lines 25010-25817 generate the `libtool` file: writes header and C config, copies function bodies from `ltmain.sh`, chooses optimized or Bourne-compatible helper functions depending on shell capability, installs the generated file, and appends the CXX tag config.
- Lines 25820-25874 post-process each libm2 Makefile by removing VPATH source prefixes from `$<`, appending `MULTISUBDIR =`, and sourcing `${multi_basedir}/config-ml.in` with `ml_norecursion=yes`.
- Lines 25880-25912 close generated `config.status`, report write failures, invoke it if creation is enabled, and warn about unrecognized options.

## State

- Compiler/linker state: `CC`, `CXX`, `LD`, `GCC`, `with_gnu_ld`, `ac_ext`, `ac_compile`, `ac_link`, `CFLAGS`, `LDFLAGS`, `LIBS`, and cached `lt_cv_*` / `ac_cv_*` variables are repeatedly saved, restored, and serialized.
- Libtool state: `lt_prog_compiler_pic_CXX`, `lt_prog_compiler_static_CXX`, `lt_cv_prog_compiler_c_o_CXX`, `archive_cmds_*`, `hardcode_*`, `library_names_spec`, `soname_spec`, `shlibpath_var`, `sys_lib_*_path_spec`, and many `*_CXX` tag variables feed generated `libtool`.
- Feature state: `confdefs.h` accumulates `#define` and `#undef` directives consumed by `config.status` to create `config.h`.
- Build-selection state: `M2_HOST_OS`, `M2_TARGET_OS`, `BUILD_PIMLIB`, `BUILD_ISOLIB`, `BUILD_CORLIB`, `BUILD_LOGLIB`, `TARGET_DARWIN_TRUE/FALSE`, and related Automake conditional variables decide which library directories are active in generated Makefiles.
- Cache/output state: `confcache`, `$cache_file`, `$CONFIG_STATUS`, `$ac_tmp`, `conf$$subs.awk`, `conf$$subs.sh`, `vpsed$$`, `tmp$$`, generated dependency files under `$(DEPDIR)`, `config.log`, and generated `libtool`/Makefiles are all created or updated.

## Dependencies

- Relies on Autoconf shell helpers and variables defined earlier in the file, including `as_fn_error`, `as_fn_exit`, `as_fn_append`, `as_fn_mkdir_p`, `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_check_type`, `ac_fn_c_check_decl`, `ac_includes_default`, `as_echo`, and `as_lineno`.
- Uses external tools discovered earlier: `$SED`, `$GREP`, `$EGREP`, `$FGREP`, `$AWK`, `$NM`, `$OBJDUMP`, `$LD`, `$CC`, `$CXX`, `$SHELL`, `diff`, `sort`, `tr`, `sed`, `grep`, `mktemp`, `mkdir`, `mv`, `rm`, and `chmod`.
- Depends on GCC/libtool support files and templates: `$ac_aux_dir/ltmain.sh`, `${multi_basedir}/config-ml.in`, `config.h.in`, Makefile templates, and Automake dependency metadata in generated Makefiles.
- Platform behavior depends on `host`, `host_os`, `host_cpu`, `host_vendor`, `target`, `with_multisubdir`, `enable_shared`, `enable_static`, `enable_fast_install`, `enable_darwin_at_rpath`, `multilib`, `gcc_no_link`, and `with_gcc_major_version_only`.

## Risks and Edge Cases

- This is generated Autoconf/libtool shell; manual edits are fragile and should usually be made in `configure.ac`, `.m4`, or template inputs, then regenerated.
- Function probes intentionally declare checked symbols as `char <name>()` to avoid builtin prototype conflicts. This is standard Autoconf style but can be misleading for symbols that are variables or macros (`daylight`, `timezone`, `tzname`, `signbit`) rather than ordinary functions.
- In `gcc_no_link=yes` mode, link tests are forbidden, so correctness depends on preexisting `ac_cv_func_*` or `ac_cv_lib_*` cache values. Missing or stale cache entries can lead to incorrect `HAVE_*` macros.
- The dynamic-linker and hardcode behavior matrix is highly platform-specific. Small changes to `host_os`, `host_cpu`, `with_multisubdir`, or `enable_shared` can disable shared library support or force relinking/disable fast install.
- Generated cache writing strips or warns about newline-containing cache variables; values with unusual quoting, braces, or shell metacharacters rely on generated sed quoting and can be hard to debug.
- `config.status` writes files by removing and moving temporary outputs. Interrupted runs can leave temporary `conf*`, `vpsed$$`, or partial generated files, though traps handle the main temporary directory.
- Makefile post-processing for libm2 directories uses a generated sed script containing `$<` and `$(srcdir)` text; unusual make syntax or template changes could make the VPATH cleanup too broad or ineffective.

## Unresolved Cross-Chunk References

- Earlier chunks define the initial Autoconf helpers, option parsing, tool discovery, libtool C tag setup, CXX state saves, `gcc_no_link`, `enable_darwin_at_rpath`, `multi_basedir`, and the beginning of the CXX libtool probe that this chunk completes.
- Earlier chunks likely contain the start of the libc/libm check generation and may define or preseed `ac_cv_func_*` values used by this chunk when link tests are disabled.
- Later behavior is mostly outside this file: generated `config.status` consumes templates and support files, then the resulting Makefiles and `libtool` drive the actual libgm2 build.
- The source M4 macros that generated the repeated Modula-2 libc/libm checks are not visible in this chunk; determining why this exact function list was selected requires inspecting `configure.ac` and libgm2-specific `.m4` inputs.
