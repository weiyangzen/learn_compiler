# Chunk Research: chunk_350458bcf278_0002

Source path: `sources/gcc/libga68/configure`
Line range: 8995-16101

## Scope

This chunk is generated Autoconf/Libtool shell code for configuring `libga68`. It starts in the middle of Darwin tool probing, continues through most of the Libtool shared-library capability detection, adds `libga68`-specific configure tests for symbol versioning and Boehm GC support, then emits and runs `config.status`. The code is declarative shell control flow rather than hand-written library logic: most "APIs" are configure flags, cache variables, generated Makefile substitutions, and generated `libtool`/`config.status` interfaces.

## APIs and User-Facing Configure Surface

- Standard Libtool options are consumed in this range:
  - `--enable-shared` and `--enable-static` select shared/static library builds, with package-list forms handled by splitting on common separators.
  - `--with-pic` sets `pic_mode`.
  - `--enable-fast-install` sets `enable_fast_install`, later adjusted when hardcoding or relinking rules make fast install impossible or unnecessary.
- Darwin-specific API:
  - `--enable-darwin-at-rpath` controls whether generated Darwin install names use `@rpath/$soname` rather than `$rpath/$soname`.
  - The option is forced off for Darwin/macOS versions before 10.5 and forced on for macOS 10.11+ / Darwin 15+ when no deployment target override is present.
- GCC/libga68-specific options:
  - `--with-gcc-major-version-only` changes `get_gcc_base_ver` from `cat` to a `sed` expression extracting only the major version.
  - `--enable-symvers` controls symbol versioning; values flow into `ga68_use_symver` and the automake conditionals `LIBGA68_USE_SYMVER`, `LIBGA68_USE_SYMVER_GNU`, and `LIBGA68_USE_SYMVER_SUN`.
  - `--enable-algol68-gc` accepts at least `no`, `yes`, and `auto`, controlling whether Boehm GC is required, optional, or disabled.
  - `--with-target-bdw-gc`, `--with-target-bdw-gc-include`, and `--with-target-bdw-gc-lib` provide multilib-aware Boehm GC roots, include directories, and library directories.
  - `--enable-algol68-gc-debug` adds `-DGC_DEBUG` but errors if GC itself is disabled or unavailable.
- Generated interfaces:
  - `ac_config_commands` is extended with `libtool`.
  - `ac_config_files` is extended with `Makefile` and `libga68.spec`.
  - `CONFIG_STATUS` supports standard `--help`, `--version`, `--config`, `--debug`, `--recheck`, `--file`, `--header`, quiet/silent, and explicit tags such as `Makefile`, `libga68.spec`, `config.h`, `depfiles`, `default-1`, and `libtool`.

## Control Flow

- Lines 8995-9124 finish Darwin `OTOOL` and `OTOOL64` discovery. The prefixed tool is preferred when `ac_tool_prefix` is set; otherwise the unprefixed tool is used with a cross-compilation warning. Missing `OTOOL64` falls back to `:`.
- Lines 9126-9237 probe Darwin linker features:
  - `-single_module` is tested by building a temporary `libconftest.dylib`.
  - `-exported_symbols_list` is tested with a small link using `conftest.sym`.
  - `-force_load` is tested by compiling an object, archiving it, and linking with `-Wl,-force_load`.
  - Results feed `_lt_dar_single_mod`, `_lt_dar_export_syms`, `_lt_dsymutil`, and `_lt_dar_allow_undefined`.
- Lines 9245-9430 parse Libtool build options and set `LIBTOOL_DEPS`, `LIBTOOL`, `LN_S`, and zsh glob-substitution behavior.
- Lines 9446-9705 initialize Libtool state:
  - Detects `objdir` as `.libs` or `_libs`.
  - Defines `LT_OBJDIR`.
  - Sets defaults such as `ofile=libtool`, `can_build_shared=yes`, `libext=a`, compiler/linker fallbacks, `cc_basename`, and optional `MAGIC_CMD` lookup for `file_magic*` dependency checks.
  - Switches Autoconf test language back to C and prepares simple compile/link test snippets.
- Lines 9720-10312 probe compiler flags:
  - For GCC, computes `lt_prog_compiler_no_builtin_flag`, optionally adding `-fno-rtti -fno-exceptions` if accepted without new warnings.
  - Chooses PIC, linker-prefix, and static-link flags by `host_os`, `host_cpu`, compiler family, and `cc_basename`.
  - Verifies the PIC flag by compiling and comparing warning output against known boilerplate.
  - Verifies the static flag by linking with adjusted `LDFLAGS`.
  - Tests support for `-c -o`, duplicated in this generated output, and decides whether hard-link locking is needed for parallel builds.
- Lines 10322-11682 determine whether the compiler/linker supports shared libraries. This is a large `host_os` matrix split between GNU-ld-compatible behavior and native linker behavior. It sets command templates such as `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `old_archive_from_new_cmds`, `whole_archive_flag_spec`, and hardcoding variables.
- Lines 11694-12480 compute dynamic linker characteristics. The control flow derives system library search paths from compiler output when using GCC, then sets `version_type`, `library_names_spec`, `soname_spec`, shared-library suffixes, runtime path variables, install/uninstall commands, and search paths per platform.
- Lines 12491-12523 derive `hardcode_action` from hardcoding capability flags. It may force `enable_fast_install=no` for relink/inherited-rpath cases or `enable_fast_install=needless` when run-time library path variables override runpaths or shared libraries are disabled.
- Lines 12532-13047 detect `dlopen` support. If `enable_dlopen` is not explicitly `yes`, it remains unknown. Otherwise the script searches platform APIs/libraries (`load_add_on`, `LoadLibrary`, `dlopen`, `shl_load`, `dld_link`, and related libraries), then optionally compiles and runs self-dlopen tests for dynamic and static executables.
- Lines 13069-13151 detect stripping support and finalize whether shared/static libraries will be built. AIX-specific namespace behavior can disable static libraries when shared libraries are enabled. At least one of `enable_shared` or `enable_static` is forced on.
- Lines 13154-13211 restore C compiler state, schedules `libtool` generation, sets Windows `lt_host_flags`, and emits `ENABLE_DARWIN_AT_RPATH` conditionals.
- Lines 13218-13687 perform libga68-specific tests:
  - Hidden visibility support is compiled with `-Werror`; success defines `HAVE_ATTRIBUTE_VISIBILITY`.
  - `malloc` is searched in the default libraries and then `-lc`; successful non-default result is added to `LIBS`.
  - `SPEC_LIBGA68_DEPS` snapshots current `LIBS`.
  - Symbol versioning is tested first with GNU `--version-script`, then on Solaris with Sun `-M` mapfile syntax. `gcc_no_link=yes` disables this path.
  - Boehm GC discovery either uses default `-lgc` or user-provided multilib paths. It validates include/lib path pairing, maps multilib directory selectors from `${CC-gcc} --print-multi-directory`, accepts `libgc.la` directly, or links and optionally runs a `GC_init`/`GC_is_init_called` test.
  - GC results populate `LIBGA68_GCFLAGS`, `LIBGA68_BOEHM_GC_INCLUDES`, `LIBGA68_BOEHM_GC_LIBS`, and `SPEC_LIBGA68_DEPS`. Darwin may replace GC libs with a static `libgc.a` and set `extra_darwin_ldflags_libga68=-Wl,-U,___algol68_main`.
- Lines 13689-13857 schedule output files, write/update `confcache`, derive `LIBOBJS`/`LTLIBOBJS`, check generated files, and assert required Automake conditionals were defined.
- Lines 13859-16101 generate `config.status`, then invoke it unless `no_create=yes`. The emitted script:
  - Recreates M4sh helpers, option parsing, recheck support, config-file/header machinery, dependency-file setup, and libtool generation.
  - Serializes many Libtool variables through quote/double-quote sanitization.
  - Writes a temporary `${ofile}T`, copies the generated configuration block, splices in pieces of `$ac_aux_dir/ltmain.sh`, adds either XSI-shell or Bourne-compatible helper functions, moves the result to `libtool`, and marks it executable.

## State and Outputs

- Cache variables set or consumed include `ac_cv_prog_OTOOL64`, `lt_cv_apple_cc_single_mod`, `lt_cv_ld_exported_symbols_list`, `lt_cv_ld_force_load`, `lt_cv_objdir`, `lt_cv_path_MAGIC_CMD`, `lt_cv_prog_compiler_rtti_exceptions`, `lt_cv_prog_compiler_pic_works`, `lt_cv_prog_compiler_static_works`, `lt_cv_prog_compiler_c_o`, `lt_cv_archive_cmds_need_lc`, `lt_cv_shlibpath_overrides_runpath`, `lt_cv_dlopen`, `lt_cv_dlopen_self`, `lt_cv_dlopen_self_static`, `gcc_cv_have_attribute_visibility`, `ac_cv_search_malloc`, and library-function probes under `ac_cv_func_*` / `ac_cv_lib_*`.
- Major Libtool state produced for later substitution includes `enable_shared`, `enable_static`, `pic_mode`, `enable_fast_install`, `objdir`, `lt_prog_compiler_wl`, `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `need_locks`, `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `module_expsym_cmds`, `hardcode_*`, `runpath_var`, `shlibpath_var`, `library_names_spec`, `soname_spec`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`, `striplib`, and `old_striplib`.
- `confdefs.h` is appended with `HAVE_DLFCN_H`, `LT_OBJDIR`, and `HAVE_ATTRIBUTE_VISIBILITY` when detected.
- Build-system substitutions and conditionals visible in this chunk include `ENABLE_DARWIN_AT_RPATH_*`, `LIBGA68_USE_SYMVER_*`, `LIBGA68_USE_SYMVER_GNU_*`, `LIBGA68_USE_SYMVER_SUN_*`, `LIBGA68_GCFLAGS`, `LIBGA68_BOEHM_GC_INCLUDES`, `LIBGA68_BOEHM_GC_LIBS`, `extra_darwin_ldflags_libga68`, and `SPEC_LIBGA68_DEPS`.
- Files written or scheduled by this chunk include temporary `conftest*`, `confcache`, `$cache_file`, `config.status`, `Makefile`, `libga68.spec`, `config.h`, dependency include placeholders under `$(DEPDIR)`, and generated `libtool`.

## Dependencies

- Autoconf helper functions and variables from earlier chunks are required throughout: `as_fn_error`, `as_fn_executable_p`, `as_fn_append`, `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_check_func`, `ac_fn_c_check_header_compile`, `as_echo`, `as_lineno`, `gcc_no_link`, `cross_compiling`, `host`, `host_os`, `host_cpu`, `target_os`, `with_cross_host`, and numerous initial substitution lists.
- Toolchain dependencies include `CC`, `LTCC`, `LD`, `AR`, `RANLIB`, `STRIP`, `NM`, `OBJDUMP`, `OTOOL`, `OTOOL64`, `DSYMUTIL`, `NMEDIT`, `LIPO`, `MAGIC_CMD`/`file`, `SED`, `GREP`, `EGREP`, `FGREP`, `AWK`, `diff`, `sort`, `uniq`, `expr`, `dump` on AIX, and platform-specific linkers/loaders.
- Runtime/environment dependencies include `PATH`, `PATH_SEPARATOR`, `IFS`, `MACOSX_DEPLOYMENT_TARGET`, `COLLECT_NAMES`, `LD_LIBRARY_PATH`/platform equivalents, `SHELL`, `CONFIG_SHELL`, and optional `RANDOM`.
- Source-tree dependencies include `$ac_aux_dir/ltmain.sh`, `${multi_basedir}/config-ml.in`, template inputs for `Makefile`, `libga68.spec`, `config.h.in`, and Automake-generated dependency include definitions in `Makefile.in`.
- Boehm GC detection depends on `<gc/gc.h>`, `GC_init`, `GC_is_init_called`, `libgc.la`, `libgc.a`, or a linkable `-lgc`.

## Risks and Edge Cases

- This is generated code with large platform matrices; manual edits are risky because many variables are mutually dependent and are expected to match Libtool/Autoconf generation patterns.
- Several checks require linking or running test programs. When `gcc_no_link=yes` or `cross_compiling=yes`, behavior changes: symbol versioning can be disabled, self-dlopen can become `cross`/unknown, and system Boehm GC runtime validation fails closed unless explicit paths use `libgc.la`.
- The Boehm GC multilib path parser relies on comma-separated `selector=path` entries matching `${CC-gcc} --print-multi-directory`. Missing include/lib pairs or absent selector matches become hard configure errors.
- Unquoted path tests such as `test -f $bdw_lib_dir/libgc.la` and `test -f $bdw_lib_dir/libgc.a` can misbehave with spaces or shell metacharacters in configured GC paths.
- Darwin logic mutates GC linking by replacing `LIBGA68_BOEHM_GC_LIBS` with a static archive and clearing `BDW_GC_LIBS` for spec output. This is intentional but can surprise downstream package/spec consumers.
- The symbol-versioning probes modify `LDFLAGS` with `-fPIC -shared` and mapfile options. If a compiler accepts the link but the target runtime semantics differ, generated conditionals may be overly optimistic.
- Dynamic linker and hardcode decisions are based on host-pattern heuristics plus limited probes. Unusual patched linkers or vendor compiler wrappers can produce incorrect `archive_cmds`, `hardcode_action`, or search paths.
- `config.status` generation performs extensive shell quoting and delimiter retry logic. Values containing newlines are removed from cache output, and unusual substitution values can still stress the generated AWK/sed machinery.

## Unresolved Cross-Chunk References

- The chunk begins after the start of Darwin auxiliary tool detection; definitions and earlier probes for `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, `ac_tool_warned`, `ac_tool_prefix`, and `lt_cv_prog_gnu_ld` are established before line 8995.
- Core Autoconf initialization, option parsing, package metadata, `ac_subst_vars`, `confdefs.h` setup, compiler selection, dependency tracking conditionals, and `gcc_no_link` setup are outside this chunk.
- The source templates consumed by `config.status` (`Makefile.in`, `libga68.spec.in`, `config.h.in`) are not visible here, so the exact use sites of `LIBGA68_*`, `SPEC_LIBGA68_DEPS`, and Libtool substitutions must be checked in those files or the merged report.
- The generated `libtool` body is only partly visible as configuration prelude plus helper insertion points; most operational libtool behavior is imported from `$ac_aux_dir/ltmain.sh`, outside this chunk.
- This chunk appears to include the tail of `configure`; any whole-file interpretation still needs earlier chunks to explain initial argument parsing, tool discovery before `OTOOL64`, Automake setup, and the definitions of all substitutions serialized near the end.
