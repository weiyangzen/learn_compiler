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
