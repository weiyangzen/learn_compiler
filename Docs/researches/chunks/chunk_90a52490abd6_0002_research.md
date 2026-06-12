# Chunk Research: chunk_90a52490abd6_0002

Source: `sources/gcc/libgm2/configure`
Line range: 9063-17537

## Scope Summary

This chunk is generated Autoconf/libtool configuration logic for libgm2. It starts in the middle of libtool tool discovery, then configures symbol extraction, archive tools, C compiler/linker capabilities, dynamic linker behavior, dlopen support, strip commands, shared/static build policy, and begins the C++ libtool tag setup. The range ends mid-test while checking whether the selected C++ PIC flag actually compiles.

## APIs And Outputs

The chunk does not define user-facing functions. Its effective API is the set of shell variables, cache variables, preprocessor definitions, and generated libtool settings consumed by later configure output and by the produced `libtool` script.

Major variables produced or updated include:

- Tool variables: `NM`, `DUMPBIN`, `OBJDUMP`, `LLVM_CONFIG`, `AR`, `AR_FLAGS`, `STRIP`, `RANLIB`, Darwin-specific `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, and `OTOOL64`.
- Libtool core variables: `max_cmd_len`, `reload_flag`, `reload_cmds`, `deplibs_check_method`, `file_magic_cmd`, `old_archive_cmds`, `old_postinstall_cmds`, `old_postuninstall_cmds`, `lock_old_archive_extraction`, `global_symbol_pipe`, `global_symbol_to_cdecl`, `global_symbol_to_c_name_address`, `need_locks`, `LIBTOOL_DEPS`, `LIBTOOL`, `objdir`, `libext`, and `can_build_shared`.
- C compiler/linker variables: `lt_prog_compiler_no_builtin_flag`, `lt_prog_compiler_wl`, `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_prog_compiler_can_build_shared`, `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `module_expsym_cmds`, `allow_undefined_flag`, `no_undefined_flag`, `whole_archive_flag_spec`, `hardcode_*`, `runpath_var`, `export_dynamic_flag_spec`, `link_all_deplibs`, `archive_cmds_need_lc`, `dynamic_linker`, `library_names_spec`, `soname_spec`, `shrext_cmds`, `shlibpath_var`, `sys_lib_search_path_spec`, and `sys_lib_dlsearch_path_spec`.
- C++ tag variables started in this chunk: `CXXCPP`, `_lt_caught_CXX_error`, `archive_cmds_need_lc_CXX`, `allow_undefined_flag_CXX`, `archive_cmds_CXX`, `archive_expsym_cmds_CXX`, `hardcode_*_CXX`, `module_cmds_CXX`, `whole_archive_flag_spec_CXX`, `GCC_CXX`, `LD_CXX`, `predep_objects_CXX`, `postdep_objects_CXX`, `predeps_CXX`, `postdeps_CXX`, `compiler_lib_search_path_CXX`, `compiler_lib_search_dirs_CXX`, `lt_prog_compiler_wl_CXX`, `lt_prog_compiler_pic_CXX`, and `lt_prog_compiler_static_CXX`.
- Cache variables: many `ac_cv_*` and `lt_cv_*` probes, including `lt_cv_path_NM`, `lt_cv_nm_interface`, `lt_cv_sys_max_cmd_len`, `lt_cv_ld_reload_flag`, `lt_cv_deplibs_check_method`, `clang_cv_is_clang`, `lt_cv_sys_global_symbol_pipe`, `lt_cv_cc_needs_belf`, `lt_cv_apple_cc_single_mod`, `lt_cv_ld_exported_symbols_list`, `lt_cv_ld_force_load`, `lt_cv_objdir`, `lt_cv_prog_compiler_*`, `lt_cv_archive_cmds_need_lc`, `lt_cv_shlibpath_overrides_runpath`, `lt_cv_dlopen*`, and C++ variants such as `lt_cv_prog_gnu_ldcxx`.
- Preprocessor output: `HAVE_DLFCN_H` is defined when `dlfcn.h` is available, and `LT_OBJDIR` is defined as the chosen object-directory prefix.

## Control Flow

The range opens by completing BSD-compatible `nm` discovery. If no usable `nm` is found, it searches for `dumpbin`/`link -dump`, validates COFF symbol output, and may use dumpbin as `NM`. It then compiles a small C object and classifies the `NM` interface as `BSD nm` or `MS dumpbin`.

It probes command-line length limits using OS-specific shortcuts for DJGPP, GNU/Hurd, Windows-like hosts, MiNT, AmigaOS, BSD/Darwin, Interix, Tru64, SCO, and generic `getconf ARG_MAX` or exponential shell tests. Shell features are then sampled for XSI parameter expansion/arithmetic, `+=`, `unset`, and ASCII/EBCDIC translation commands.

The libtool reload command defaults to `ld -r`, with a Darwin GCC override using the compiler driver. `objdump` is discovered and used in dependent-library recognition. `deplibs_check_method` is selected from a large `host_os` table, choosing between `pass_all`, `match_pattern`, or `file_magic` methods and setting file magic helpers where needed.

Archive LTO plugin support is configured in two passes. For clang, it looks for `LLVMgold.so` via `CC --print-file-name` or `llvm-config --libdir`, validates it by running `ar --plugin ... rc`, and stores a plugin option. Otherwise it looks for GCC LTO plugin names through `CC --print-prog-name`/`--print-file-name`, validates with `ar`, and appends the plugin option to `AR` and `RANLIB` if their `--help` output advertises `--plugin`.

Static archive commands are assembled from `AR`, `AR_FLAGS`, and `RANLIB`; OpenBSD uses `ranlib -t`, Darwin enables `lock_old_archive_extraction`. The global symbol pipe is then built by OS and `nm` flavor. It compiles a C test file containing `nm_test_var` and `nm_test_func`, runs `NM | sed/awk`, generates C declarations and a `lt__PROGRAM__LTX_preloaded_symbols` array from the parsed symbols, links that generated file, and only keeps the pipe if the end-to-end test succeeds.

The script accepts `--enable-libtool-lock`, adjusts platform-specific linker flags for IA64 HP-UX, IRIX ABIs, several 32/64-bit Linux-like ABIs, SCO `-belf`, and Solaris 64-bit mode. For Darwin/Rhapsody it discovers Apple toolchain helpers and tests `-single_module`, `-exported_symbols_list`, and `-force_load`, then derives Darwin allow-undefined, export-symbol, `dsymutil`, archive, and module commands.

The C libtool setup parses `--enable-shared`, `--enable-static`, `--with-pic`, and `--enable-fast-install`, fixes `LIBTOOL` to the in-tree script, detects the libtool object directory, and seeds C defaults. It tests compiler noise baselines, `-fno-builtin` and optionally `-fno-rtti -fno-exceptions` for GCC, PIC flags, static flags, `-c -o`, hard-link locking fallback, and then enters a broad `host_os`/`host_vendor`/`host_cpu` table for shared library link support.

The C shared-link table decides `archive_cmds`, export-symbol variants, hardcoding style, rpath/runpath handling, whole-archive support, static-runtime behavior, and whether shared libraries can be built. Darwin gets special `@rpath` handling. HP-UX, IRIX, Solaris, AIX, Windows-like targets, OpenBSD, OS/2, UnixWare/SCO, and many others get platform-specific commands.

After C archive command selection, it determines whether `-lc` must be explicitly injected, computes dynamic linker characteristics and library naming/search conventions, chooses hardcode action (`relink`, `immediate`, or `unsupported`), configures dlopen support when enabled, checks whether programs can `dlopen(0)` and whether static programs can do the same, configures strip commands, and reports final shared/static build decisions.

The chunk then begins the C++ libtool tag. It sanity-checks the C++ preprocessor if a usable `CXX` exists, initializes C++ tag variables, temporarily switches `CC` to `CXX`, rediscovers the linker for the C++ compiler, builds a C++ shared-library capability table, extracts compiler pre/post dependencies by parsing verbose link output, applies Interix/Sun C++ overrides, computes compiler library search directories, and begins C++ PIC/static/wl flag selection. The chunk stops during the generated compile test for `lt_prog_compiler_pic_CXX`.

## State And Side Effects

This chunk mutates the configure process state heavily. It repeatedly rewrites `CC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, `ac_ext`, `ac_compile`, `ac_link`, `compiler`, `GCC`, `LD`, and related saved/restored variables while probing features.

It creates and removes many temporary files and directories: `conftest.*`, `conftst*`, `conftest.a`, `conftest.nm`, `conftest.sym`, `libconftest.*`, `.libs`, and C++ test outputs. It also executes test programs unless cross compiling, especially for dlopen self-tests. Some link tests abort through `as_fn_error` when `gcc_no_link=yes`, so this range assumes link tests are still allowed for those probes.

It writes to `confdefs.h` through generated here-doc appends for `HAVE_DLFCN_H` and `LT_OBJDIR`. It emits diagnostics and warnings to configure output and `config.log`, including warnings for unprefixed cross tools, unusable file magic commands, failed archive plugin invocations, unsafe parallel builds when `-c -o` and hard-link locking fail, and unsupported Darwin `@rpath` deployment targets.

## Dependencies

The chunk depends on earlier configure setup for standard Autoconf variables and helper functions: `as_fn_executable_p`, `as_fn_error`, `ac_fn_c_try_link`, `ac_fn_cxx_try_link`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_func`, `ac_fn_cxx_try_cpp`, `as_echo`, `as_echo_n`, and the `ac_cv_*` compiler state.

It also depends on previously selected tools and variables: `CC`, `CXX`, `CPP`, `CXXCPP`, `CFLAGS`, `CXXFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `GCC`, `GXX`, `LD`, `lt_cv_prog_gnu_ld`, `ltmain`, `host`, `host_os`, `host_cpu`, `host_vendor`, `host_alias`, `build_os`, `cross_compiling`, `PATH`, `PATH_SEPARATOR`, `ac_tool_prefix`, `ac_executable_extensions`, `ac_ext`, `ac_objext`, `ac_exeext`, `PACKAGE`, `with_multisubdir`, and `MACOSX_DEPLOYMENT_TARGET`.

External commands used or discovered include shell builtins plus `nm`, `dumpbin`, `link -dump`, `objdump`, `llvm-config`, `ar`, `strip`, `ranlib`, `file`, `sysctl`, `getconf`, `expr`, `tr`, `sed`, `awk`, `grep`/`egrep`, `sort`, `uniq`, `mv`, `rm`, `mkdir`, `rmdir`, `chmod`, `ln`, `touch`, `ldconfig`, Apple tools, AIX `dump`, and compiler/linker drivers. Several platform branches assume platform-specific tools such as `cygpath`, `emxexp`, `emximp`, `a2ixlibrary`, or `/usr/bin/file`.

## Risks And Edge Cases

- The file is generated shell code. Manual edits here are fragile unless mirrored in the upstream Autoconf/libtool macros that generated it.
- Many tests rely on executing compiled programs or link commands. Cross builds avoid some runtime checks but can still be affected by unprefixed host tools, cached variables, or `GCC_NO_EXECUTABLES`.
- Tool discovery allows user overrides, cached values, and fallback to unprefixed tools. In cross builds this can silently select host `ar`, `ranlib`, `objdump`, or `file` after only a warning.
- LTO plugin injection mutates `AR` and `RANLIB` command strings. Incorrect plugin discovery can break archive creation, especially when `CC --print-file-name` returns a non-usable path or tool `--help` output differs.
- Several probes compare compiler/linker stderr against a captured boilerplate. Extra warnings from wrappers, environment flags, or localized tools may incorrectly mark valid flags as unsupported.
- The global symbol pipe depends on platform-specific `nm` output and generated sed/awk expressions. Failure disables preloaded-symbol support by clearing `lt_cv_sys_global_symbol_to_cdecl`.
- Dynamic linker tables encode many old and niche platform behaviors. Incorrect `host_os`, `host_cpu`, ABI, or `LD` mode detection can produce wrong sonames, rpaths, extension names, or shared-library commands.
- The Linux dynamic-linker section reads `/etc/ld.so.conf` and included files with shell/awk expansion. It is intended for build host probing but can make results dependent on local system configuration.
- Darwin `@rpath`, deployment target, `-force_load`, and `dsymutil` behavior is split between earlier Darwin helper tests and later archive command selection. A mismatch can affect install names or debug-symbol generation.
- The C++ section starts but does not finish in this chunk. The final result of the C++ PIC test, static flag test, `-c -o` test, hardcode policy, dynamic-linker setup, and final C++ tag serialization are outside this line range.

## Unresolved Cross-Chunk References

- The chunk begins after earlier discovery of `tmp_nm`, `tmp_nm_to_nm`, `LD`, `GCC`, `lt_cv_prog_gnu_ld`, compiler setup, host triplet variables, and Autoconf helper definitions.
- The generated libtool script emission that consumes the variables set here is outside this chunk.
- The C++ PIC flag test begins at the end of the range and continues in the next chunk; `lt_cv_prog_compiler_pic_works_CXX` and downstream C++ tag variables are unresolved here.
- Earlier C++ preprocessor logic appears before this chunk as well as in this chunk; the first occurrence is outside the requested range and may have established cached `CXXCPP` behavior before the C++ libtool tag repeats it.
- Any relation between these generated configure checks and libgm2-specific `Makefile` substitutions, Modula-2 runtime options, or top-level GCC configure policy must be resolved in surrounding chunks or generated output sections.
