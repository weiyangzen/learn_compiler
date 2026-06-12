# Chunk Research: chunk_26f8a58ca008_0002

Source path: `sources/gcc/libgrust/configure`
Line range: 9009-17261

## Scope

This chunk is generated Autoconf/libtool shell code from the middle and tail of `libgrust`'s `configure` script. It starts while finishing Darwin tool discovery, configures most of the C libtool tag, then configures a C++ libtool tag, computes GCC multilib/install directory variables for `libgrust`, queues generated Makefiles and the `libtool` config command, writes the configure cache, validates automake conditionals, and begins emitting `config.status`.

The code is not a normal library API. Its public surface is the configure-time command-line options, environment variables, cache variables, generated `confdefs.h` definitions, generated `libtool` settings, generated Makefiles, and generated `config.status` script.

## APIs And Configuration Surface

- Darwin tool probes complete for `nmedit`, `lipo`, `otool`, and `otool64`. Each probe first prefers host-prefixed tool names via `ac_tool_prefix`, then falls back to unprefixed names, warning during cross compilation when using unprefixed tools.
- Darwin linker capability probes check `-single_module`, `-exported_symbols_list`, and `-force_load`. Results populate `lt_cv_apple_cc_single_mod`, `lt_cv_ld_exported_symbols_list`, `lt_cv_ld_force_load`, `_lt_dar_allow_undefined`, `_lt_dar_single_mod`, `_lt_dar_export_syms`, and `_lt_dsymutil`.
- Header detection for `dlfcn.h` defines `HAVE_DLFCN_H` when available.
- Libtool user options are parsed:
  - `--enable-shared`, defaulting to yes, with package-list handling.
  - `--enable-static`, defaulting to yes, with package-list handling.
  - `--with-pic`, setting `pic_mode`.
  - `--enable-fast-install`, defaulting to yes.
  - Darwin-specific `--enable-darwin-at-rpath`, forced off before macOS 10.5/Darwin 9 and forced on for macOS 10.11+/Darwin 15+ defaults.
- Libtool output variables are set, notably `LIBTOOL_DEPS="$ltmain"` and `LIBTOOL='$(SHELL) $(top_builddir)/libtool'`.
- The object directory probe sets `objdir` and defines `LT_OBJDIR` in `confdefs.h`.
- C tag variables are computed for PIC, static linking, `-c -o`, locking, shared-library linker commands, dynamic linker behavior, stripping, and final shared/static build decisions.
- C++ tag variables are computed in parallel under `_CXX` suffixes, including C++ preprocessor sanity, C++ linker path/GNU-ld checks, shared-library commands, dependency pre/post objects, compiler library search paths, PIC/static/`-c -o` support, exported symbols, libc-linking needs, dynamic linker characteristics, and hardcode behavior.
- GCC directory variables are computed:
  - `build_noncanonical`, `host_noncanonical`, and `target_noncanonical`.
  - `build_subdir`, overridable `build_libsubdir`, `host_subdir`, and `target_subdir`.
  - `version_specific_libs` from `--enable-version-specific-runtime-libs`.
  - `toolexecdir` and `toolexeclibdir`, including `CC -print-multi-os-directory`.
- Automake/libgrust outputs are queued:
  - `ac_config_commands="$ac_config_commands libtool"`.
  - `libformat_parser/Makefile`.
  - `libproc_macro_internal/Makefile`.
- `--with-gcc-major-version-only` adjusts `get_gcc_base_ver` from `cat` to a sed expression that extracts the GCC major version.
- The chunk starts creating `config.status`, including portable shell support functions and usage text.

## Control Flow

The chunk is mostly linear configure-time probing, with large nested `case` tables on `host_os`, `host_cpu`, `host_vendor`, compiler basename, and linker kind.

The main flow is:

1. Finish host-prefixed and fallback tool discovery for Darwin-specific tools.
2. Run Darwin linker feature tests by creating temporary C sources, archives, or symbol files, invoking `$LTCC`, `$CC`, `$AR`, and linker flags, then caching yes/no results.
3. Check `dlfcn.h` and parse libtool feature switches for shared/static/PIC/fast-install behavior.
4. Initialize libtool common state and determine `.libs` versus `_libs` object directory.
5. Build the default C libtool tag:
   - capture compiler/linker boilerplate;
   - choose no-builtin, PIC, static, and linker-wrapper flags;
   - compile/link probe whether flags work;
   - decide locking strategy when `-c -o` is unsupported;
   - compute shared-library link commands for GNU ld or native linkers;
   - decide whether `-lc` must be explicit;
   - compute dynamic-linker naming, runtime path, install, and hardcoding semantics;
   - probe dlopen/self-dlopen and stripping support;
   - finalize shared/static build decisions.
6. If a usable `CXX` exists, sanity-check `CXXCPP`, then build the C++ libtool tag with separate `_CXX` variables while temporarily replacing `CC`, `LD`, `GCC`, and GNU-ld cache state with C++ equivalents.
7. Restore C compiler context after the C++ tag.
8. Register `libtool` as a config command and compute GCC/libgrust build, host, target, and installation variables.
9. Queue Makefile outputs and write final configure status messages.
10. Write or update the configure cache, derive `DEFS`, normalize `LIBOBJS`/`LTLIBOBJS`, validate conditionals, and begin generating the executable `config.status` script.

Many probes abort through `as_fn_error` if link tests are attempted after `GCC_NO_EXECUTABLES` set `gcc_no_link=yes`. Other failure paths disable capabilities rather than aborting, such as setting `ld_shlibs=no`, `can_build_shared=no`, clearing PIC/static flags, or forcing `enable_shared=no`.

## State And Data Effects

- Sets command variables such as `NMEDIT`, `LIPO`, `OTOOL`, `OTOOL64`, `MAGIC_CMD`, `LTCC`, `LTCFLAGS`, `compiler`, `compiler_DEFAULT`, `LD`, `LDCXX`, and `LIBTOOL`.
- Mutates libtool capability variables: `can_build_shared`, `enable_shared`, `enable_static`, `enable_fast_install`, `enable_dlopen`, `enable_dlopen_self`, `enable_dlopen_self_static`, `need_locks`, `pic_mode`, `objdir`, `libext`, and `shrext_cmds`.
- Populates many libtool command templates and policy variables: `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `module_expsym_cmds`, `old_archive_cmds`, `old_archive_from_new_cmds`, `export_symbols_cmds`, `hardcode_*`, `whole_archive_flag_spec`, `allow_undefined_flag`, `no_undefined_flag`, `runpath_var`, `shlibpath_var`, `library_names_spec`, `soname_spec`, `finish_cmds`, `postinstall_cmds`, and `postuninstall_cmds`; most have C++ equivalents with `_CXX`.
- Defines `LT_OBJDIR` and may define `HAVE_DLFCN_H` in `confdefs.h`.
- Creates and removes many temporary files and directories: `conftest.*`, `conftest.err`, `conftest.sym`, `libconftest.*`, `.libs`, `conftest/`, `out/`, `confcache`, and generated `config.status`.
- Updates the configure cache file when writable and changed.
- Computes `DEFS` by transforming `confdefs.h`.
- Computes `LIBOBJS` and `LTLIBOBJS` from `LIBOBJS`.
- Validates required automake conditional variables: `MAINTAINER_MODE`, `AMDEP`, `am__fastdepCC`, `am__fastdepCXX`, `am__fastdepCCAS`, and `TARGET_LIBRARY`.
- Writes `config.status` with portable shell initialization, helper functions such as `as_fn_error`, `as_fn_exit`, `as_fn_append`, `as_fn_mkdir_p`, `as_fn_executable_p`, and metadata for `CONFIG_FILES`/`CONFIG_COMMANDS`.

## Dependencies

- Autoconf shell helpers and variables defined before this chunk: `as_fn_executable_p`, `as_fn_error`, `as_fn_append`, `ac_fn_c_try_link`, `ac_fn_cxx_try_link`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_func`, `ac_fn_cxx_try_cpp`, `as_echo`, `as_me`, `as_lineno`, `confdefs.h`, `ac_ext`, `ac_objext`, `ac_exeext`, `cache_file`, `ac_configure_args`, and many others.
- Toolchain variables and tools: `CC`, `CXX`, `CPP`, `CXXCPP`, `LTCC`, `LD`, `AR`, `RANLIB`, `NM`, `OBJDUMP`, `STRIP`, `DSYMUTIL`, `SED`, `GREP`, `EGREP`, `AWK`/`awk`, `diff`, `expr`, `dump`, `strings`, `ln`, `mkdir`, `chmod`, `mv`, `sort`, `uniq`, and platform-specific tools such as `file`, `nmedit`, `lipo`, `otool`, `otool64`, `a2ixlibrary`, `emxexp`, `cygpath`, and `ldconfig`.
- Host/build/target variables from earlier configure logic: `build`, `build_alias`, `host`, `host_alias`, `host_os`, `host_cpu`, `host_vendor`, `target_alias`, `with_target_subdir`, `with_cross_host`, `with_multisubdir`, `MACOSX_DEPLOYMENT_TARGET`, `GCC`, `GXX`, `ac_tool_prefix`, and `cross_compiling`.
- Libtool inputs from earlier chunks: `ltmain`, `lt_cv_prog_gnu_ld`, `deplibs_check_method`, `file_magic_cmd`, `file_magic_test_file`, `global_symbol_pipe`, `lt_NL2SP`, `reload_flag`, `reload_cmds`, `old_archive_cmds`, and `gcc_no_link`.
- Build-system files and directories outside the chunk: top-level `gcc` directory detection, sibling `../host-${host_noncanonical}`, templates for `libformat_parser/Makefile` and `libproc_macro_internal/Makefile`, and later `config.status` templates/actions.

## Risks And Invariants

- This chunk begins mid-probe: the preceding lines establish the initial Darwin tool search state for `NMEDIT`. A merged report must include the start of that block to avoid losing the first branch.
- Generated libtool ordering is fragile. The script explicitly warns that the macro order lacks encapsulation; moving tests can corrupt global variables such as `CC`, `LD`, `GCC`, `with_gnu_ld`, `compiler`, and cached `lt_cv_*` values.
- Link tests after `GCC_NO_EXECUTABLES` are fatal. Cross or no-executable builds must avoid paths that require `ac_fn_c_try_link`/`ac_fn_cxx_try_link`.
- Host `case` tables encode platform-specific linker behavior. Wrong `host_os`, compiler basename, or GNU-ld detection can silently produce invalid `archive_cmds`, incorrect runtime paths, or disabled shared library support.
- `eval` is heavily used to build command lines and parse command output. User-provided flags, tool paths, and cache values need correct shell quoting; malformed values can break probes or generated libtool commands.
- Temporary file cleanup is broad (`$RM conftest*`, `$RM -r conftest*`) and assumes configure runs in a scratch build directory. Running in a directory with important matching names would be unsafe.
- Dynamic linker and rpath decisions affect testability and install behavior. Darwin `@rpath` defaults are version-sensitive; Linux `RUNPATH` probing changes `shlibpath_overrides_runpath`; AIX and HP-UX hardcoding paths are especially stateful.
- C++ tag generation temporarily overrides C variables and then restores them. Failed restoration would pollute subsequent C configure logic and generated `config.status`.
- Some repeated probes, especially `-c -o`, appear duplicated due to macro expansion. They depend on cache variables to avoid inconsistent second results.
- The cache writer intentionally drops variables containing newlines and warns for cache variables. This is portable but can lose unusual cached values.
- `DEFS` generation performs shell and make escaping through sed. Incorrect macro contents in `confdefs.h` could propagate bad `-D` flags into generated Makefiles.
- Automake conditional validation is a hard stop. Any conditional defined only under an unexecuted earlier branch will cause configure failure here.

## Unresolved Cross-Chunk References

- The first visible line is inside an existing `if` block from the previous chunk, so the full setup for `NMEDIT` discovery is outside this chunk.
- Earlier chunks define initial compiler discovery, host/build/target canonicalization, Autoconf helper functions, libtool support variables, and the cache defaults consumed here.
- Later lines after 17261 finish the generated `config.status` script, perform substitutions, run config commands such as `libtool`, and instantiate queued Makefiles. This chunk only reaches the beginning of that emitted script.
- The actual Makefile templates and generated `libtool` body are not visible here; this chunk only computes and queues the variables used to create them.
- Platform command templates reference libtool runtime helper functions such as `func_echo_all`, which are provided by generated libtool/ltmain logic outside this line range.
