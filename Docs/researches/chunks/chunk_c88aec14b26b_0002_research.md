# Chunk Research: chunk_c88aec14b26b_0002

Source: `sources/gcc/libgfortran/configure`
Line range: 9093-17459

## Scope

This chunk is generated Autoconf/libtool shell code in `libgfortran`'s `configure` script. It begins in the fallback, non-prefixed Darwin tool lookup for `dsymutil` and runs through most of the C and Fortran libtool configuration machinery, `LIBM` and host flags setup, GNU Fortran compiler discovery and validation, large-file feature checks, basic integer pointer type checks, header probing, and the start of `gstdint.h` fallback size detection. The chunk ends in the middle of the `sizeof(char)` fallback branch.

## APIs and Probes

- Program lookup APIs/macros:
  - Uses Autoconf-style cached variables such as `ac_cv_prog_ac_ct_DSYMUTIL`, `ac_cv_prog_NMEDIT`, `ac_cv_prog_LIPO`, `ac_cv_prog_OTOOL`, `ac_cv_prog_OTOOL64`, and `ac_cv_prog_FC`.
  - Searches `$PATH` with `as_fn_executable_p`, `$PATH_SEPARATOR`, and `$ac_executable_extensions`.
  - Falls back to no-op `:` for missing Darwin tools such as `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, and `OTOOL64`.
- Compile/link test APIs:
  - Uses `ac_fn_c_try_link`, `ac_fn_c_try_compile`, `ac_fn_fc_try_compile`, `ac_fn_fc_try_link`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_type`, `ac_fn_c_check_func`, and `ac_fn_c_compute_int`.
  - Writes temporary `conftest.$ac_ext` sources and cleans `conftest*`, object files, executables, error files, and platform side effects such as `conftest.dSYM`.
  - Guards forbidden link tests with `if test x$gcc_no_link = xyes; then as_fn_error ...`.
- Libtool-facing APIs/variables:
  - Establishes `LIBTOOL_DEPS`, `LIBTOOL`, `objdir`, `LT_OBJDIR`, `ofile=libtool`, `can_build_shared`, `libext`, `compiler_DEFAULT`, and many untagged and `FC`-tagged libtool variables.
  - Computes command templates such as `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `export_symbols_cmds`, `whole_archive_flag_spec`, `old_archive_cmds`, and their `_FC` variants.
  - Configures hardcoding and relink behavior through `hardcode_*`, `runpath_var`, `shlibpath_var`, `shlibpath_overrides_runpath`, `hardcode_action`, and `enable_fast_install`.
- Library and system feature APIs:
  - Checks `dlfcn.h`, dynamic loading functions/libraries (`dlopen`, `shl_load`, `dld_link`, `-ldl`, `-ldld`, `-lsvld`), and self-`dlopen` behavior when enabled.
  - Computes `LIBM` by platform, checking `_mwvalidcheckl` in `-lmw` for NCR System V and `cos` in `-lm` elsewhere.
  - Checks large-file support via compiler flags, `_FILE_OFFSET_BITS`, and `_LARGE_FILES`.
  - Checks `off_t`, `intptr_t`, `uintptr_t`, `ptrdiff_t`, the configured `ac_header_list`, and candidate integer headers for `gstdint.h`.

## Control Flow

- Darwin tool discovery continues from the previous chunk. For each tool, the script first tries a triplet-prefixed name when `ac_tool_prefix` is set, then this chunk falls back to the unprefixed tool and warns once if cross-compiling with an unprefixed cross tool.
- Darwin linker probes test:
  - `-single_module` by building `libconftest.dylib`.
  - `-exported_symbols_list` through a C link test.
  - `-force_load` by creating `libconftest.a`, linking it, and grepping the resulting binary.
  Results feed `_lt_dar_single_mod`, `_lt_dar_export_syms`, `_lt_dsymutil`, and `_lt_dar_allow_undefined`.
- Libtool option parsing handles `--enable-shared`, `--enable-static`, `--with-pic`, and `--enable-fast-install`, including package-list forms of shared/static enablement.
- The untagged C libtool path initializes compiler/linker defaults, detects PIC/static/`-c -o` support, determines lock safety for parallel builds, and then runs a large `case $host_os` matrix to decide whether shared libraries can be built and how.
- Dynamic linker characterization sets naming/versioning/search-path behavior per platform, then computes whether library paths are hardcoded immediately, by relink, or unsupported. This also changes `enable_fast_install`.
- Optional dlopen support is configured only if `enable_dlopen=yes`; otherwise dlopen-related feature variables remain `unknown`.
- After C libtool setup, this chunk configures `LIBM`, Windows `lt_host_flags`, Darwin `ENABLE_DARWIN_AT_RPATH_TRUE/FALSE`, and then switches into Fortran mode.
- Fortran setup discovers `gfortran`, reports compiler version, checks whether it is GNU Fortran by compiling a preprocessed `.F` file that requires `__GNUC__`, sets default `FCFLAGS`, and sets `GFC`.
- The `FC` libtool tag mirrors much of the C libtool flow with `_FC` variables: dependency extraction from verbose link output, PIC/static/`-c -o` tests, shared library command selection, dynamic linker characterization, and hardcode action computation.
- After restoring `CC`/`GCC` and C mode, the script sets `extra_ldflags_libgfortran=-Wl,-single_module` for Darwin 4-7, then requires a working GNU Fortran compiler by compiling a small program with a constant `sin` expression.
- The final section starts C feature checks for large files, types, headers, and integer-width support. The chunk ends during the `SIZEOF_CHAR` fallback computation.

## State Mutations

- Tool variables set or normalized in this chunk include `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, `OTOOL64`, `MAGIC_CMD`, `FC`, `GFC`, `LIBM`, `lt_host_flags`, and `extra_ldflags_libgfortran`.
- Cache variables populated include many `ac_cv_*` and `lt_cv_*` entries for tools, headers, compiler options, linker features, dynamic loader behavior, libraries, type availability, large-file settings, and integer header capabilities.
- `confdefs.h` receives generated defines including `HAVE_DLFCN_H`, `LT_OBJDIR`, `_FILE_OFFSET_BITS`, `_LARGE_FILES`, replacement definitions for missing `off_t`, `intptr_t`, and `uintptr_t`, plus `HAVE_INTPTR_T`, `HAVE_UINTPTR_T`, `HAVE_PTRDIFF_T`, and `HAVE_<header>` entries.
- Global libtool state is repeatedly initialized and refined:
  - Untagged C variables: `archive_cmds`, `archive_expsym_cmds`, `allow_undefined_flag`, `hardcode_*`, `whole_archive_flag_spec`, `dynamic_linker`, `library_names_spec`, `soname_spec`, `shrext_cmds`, `sys_lib_*`, `enable_shared`, `enable_static`, `enable_fast_install`.
  - Fortran-tag variables: matching `_FC` forms plus dependency variables `predep_objects_FC`, `postdep_objects_FC`, `predeps_FC`, `postdeps_FC`, `compiler_lib_search_path_FC`, and `compiler_lib_search_dirs_FC`.
- The script temporarily switches language context between C and Fortran by changing `ac_ext`, `ac_compile`, `ac_link`, and `ac_compiler_gnu`.
- It appends `libtool` to `ac_config_commands`.

## Dependencies

- Shell and Autoconf runtime helpers from earlier chunks: `$as_echo`, `$as_echo_n`, `as_fn_executable_p`, `as_fn_error`, `as_tr_sh`, `as_tr_cpp`, `ac_fn_*`, `ac_includes_default`, and compiler/link templates.
- Build tools and commands: `$CC`, `$FC`, `$GFORTRAN`, `$LD`, `$AR`, `$RANLIB`, `$NM`, `$OBJDUMP`, `$STRIP`, `$GREP`, `$EGREP`, `$SED`, `$ECHO`, `$RM`, `awk`, `diff`, `expr`, `sort`, `uniq`, `strings`, `dump`, `file`, `ldconfig`, and Darwin-specific tools when present.
- Platform variables and inputs: `$host`, `$host_os`, `$host_cpu`, `$host_vendor`, `$host_alias`, `$target`, `$with_cross_host`, `$with_multisubdir`, `$MACOSX_DEPLOYMENT_TARGET`, `$HPUX_IA64_MODE`, `$PATH`, `$PATH_SEPARATOR`, `$LDFLAGS`, `$CFLAGS`, `$CPPFLAGS`, `$FCFLAGS`, `$LIBS`, `$enable_*`, and `$with_pic`.
- Libtool macro context from prior generated code: `ltmain`, `lt_cv_prog_gnu_ld`, `deplibs_check_method`, `file_magic_cmd`, `file_magic_test_file`, `global_symbol_pipe`, `reload_cmds`, `old_archive_cmds`, `need_locks`, and Darwin helper values such as `wl`/`single_module`.

## Risks and Edge Cases

- This is generated configure code with duplicated C and `FC` libtool blocks; small manual edits risk desynchronizing tagged and untagged behavior.
- Many probes execute compiler/linker commands and inspect warning output. Toolchains that emit unexpected diagnostics can cause feature detection to fail even when the feature works.
- Cross builds are fragile in this chunk:
  - Unprefixed tool fallbacks are accepted with only a warning.
  - Runtime checks such as self-`dlopen` are reduced to `cross`.
  - Link tests are fatal after `GCC_NO_EXECUTABLES`.
- Some paths use host files such as `/etc/ld.so.conf`, `/usr/libexec/ld.so`, `/usr/bin/objformat`, and AIX `dump`, so results depend on the build host filesystem.
- Darwin behavior depends on deployment target and host OS version. `@rpath` is disabled for pre-10.5 targets and forced on for macOS 10.11+/Darwin 15+ defaults; earlier Darwin also gets `-single_module` for libgfortran.
- The script conditionally mutates shared/static defaults on AIX and when shared support is unavailable; downstream Makefile/libtool output depends on these side effects.
- The chunk ends mid-test for `sizeof(char)`, so the observed state at line 17459 is incomplete until the next chunk completes the `ac_cv_sizeof_char` branch and likely continues manual integer typedef generation for `gstdint.h`.

## Unresolved Cross-Chunk References

- The first line of this chunk is inside a broader Darwin tool-detection block. The prefixed `DSYMUTIL` lookup and earlier tool initialization are in the previous chunk.
- Variables such as `ltmain`, `compiler`, `GCC`, `LD`, `AR_FLAGS`, `reload_flag`, `reload_cmds`, `old_archive_cmds`, `ac_header_list`, `enable_dlopen`, `enable_darwin_at_rpath`, and several Darwin helper variables are defined or introduced before this range.
- `ac_config_commands="$ac_config_commands libtool"` is recorded here, but the actual `libtool` config command body and output generation are outside this chunk.
- The `gstdint.h` decision tree starts here but is not complete. This range reaches the `sizeof(char)` check at line 17459 and leaves the rest of that check plus any subsequent integer typedef/config header generation to the next chunk.
