# Chunk Research: chunk_4c122bffad10_0002

Source path: `sources/gcc/libgcobol/configure`  
Line range: 9116-17142

## Scope

This chunk covers a large generated-autoconf/libtool section for `libgcobol`. It starts in the middle of the initial C libtool probe, completes C shared-library and dynamic-linker configuration, performs project-level math library and Darwin rpath checks, discovers and validates the C++ compiler, builds the C++ libtool tag, calculates GCC runtime install directories, and begins the gnulib/gettext-style iconv detection path.

## APIs and Entry Points

- The visible code is shell configure logic, not a callable application API. Its externally visible interface is the `configure` script options and generated substitutions/definitions consumed by later Makefile and config generation.
- Libtool-facing state for C is established through variables such as `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_prog_compiler_wl`, `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `hardcode_*`, `export_symbols_cmds`, `dynamic_linker`, `library_names_spec`, `shrext_cmds`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`, `enable_shared`, `enable_static`, and `enable_fast_install`.
- The `libtool` config command is registered by appending `libtool` to `ac_config_commands`.
- Project-level substitutions include `LIBM`, `ENABLE_DARWIN_AT_RPATH_TRUE`, `ENABLE_DARWIN_AT_RPATH_FALSE`, `CXX`, `CXXFLAGS`, `CXXCPP`, `CXXDEPMODE`, `am__fastdepCXX_TRUE`, `am__fastdepCXX_FALSE`, `toolexecdir`, `toolexeclibdir`, `LIBICONV`, `LTLIBICONV`, and `INCICONV`.
- Generated config definitions visible in this chunk include `HAVE_ICONV` when iconv is found and passes the working-iconv test, plus the opening of the `ICONV_CONST` definition at the chunk end.
- User/configure options handled in this range include `--enable-darwin-at-rpath`, `--with-gnu-ld`, `--with-toolexeclibdir`, `--enable-rpath`, `--with-libiconv-prefix`, and `--with-libiconv-type`.

## Control Flow

The chunk opens by completing a C compiler probe for `-fno-rtti -fno-exceptions`, then establishes C PIC, static, and linker-wrapper flags from `host_os`, `host_cpu`, `GCC`, and `cc_basename`. It compiles small conftests to verify the selected PIC flag, links with the static flag to validate static linking, and tests `-c -o` support twice through the standard libtool generated path. If `-c -o` is unavailable and hard-link locking cannot be trusted, it warns that parallel make may be unsafe and sets `need_locks=warn`; otherwise it disables locks.

The C shared-library block initializes libtool variables to conservative defaults, then branches first on GNU-ld interface usage and then on target OS. Each target branch populates shared-library creation commands, export-symbol commands, hardcoding policy, undefined-symbol policy, whole-archive support, module commands, runtime path variables, and special postinstall behavior. It has substantial host-specific branches for AIX, Darwin, GNU/Linux, Solaris, HP-UX, IRIX, Windows-family hosts, OpenBSD, SCO/UnixWare, VxWorks, and others. Several branches run link tests, inspect linker help text, inspect `dump -H` output on AIX, or parse `LD -v` output to decide whether shared libraries are reliable.

After C shared-library command synthesis, the script decides whether explicit `-lc` is needed by compiling a conftest and evaluating the generated archive command under verbose flags, checking for ` -lc ` in the command output. Dynamic-linker characteristics are then calculated per host, including library naming schemes, soname patterns, extension commands, loader environment variables, install/finalization commands, library search paths, and whether the dynamic loader path overrides embedded runpaths. On Linux-like hosts it can link a conftest with an artificial `$libdir`, use `objdump -p` to detect `RUNPATH`, and parse `/etc/ld.so.conf` includes into the default runtime search path.

The hardcode decision maps the gathered C linker capabilities into `hardcode_action` (`relink`, `immediate`, or `unsupported`) and can adjust `enable_fast_install`. If `enable_dlopen` is active, the script selects a runtime loading API (`load_add_on`, `LoadLibrary`, `dlopen`, `dyld`, `shl_load`, or `dld_link`) through OS cases and link checks, then optionally builds and runs programs that call `dlopen(0, ...)` to detect self-dlopen and static self-dlopen support. Cross builds record `cross` rather than executing test programs.

The script next selects strip commands for libraries, reports final shared/static library build decisions, restores C compiler variables, registers libtool generation, and forces `enable_dlopen=yes`. It computes `LIBM` by host, avoiding libm where not needed and probing `_mwvalidcheckl` in `-lmw` plus `cos` in `-lm` on NCR SysV, or just `cos` in `-lm` elsewhere. Darwin rpath automake conditionals are set from `enable_darwin_at_rpath`.

The visible C++ path switches `ac_ext` and compiler commands to C++, discovers `CXX` from prefixed and unprefixed compiler names, reports compiler versions, tests whether the compiler is GNU C++, and establishes default `CXXFLAGS` based on `-g` support and `GXX`. Automake dependency tracking is tested by running `depcomp` in a temporary directory over candidate depmodes and validating generated `.Po` contents. The C++ preprocessor is then discovered and sanity-checked with valid and invalid header tests; failure aborts configure.

For the C++ libtool tag, the script initializes `*_CXX` variants of the C libtool variables, temporarily swaps `CC` to the C++ compiler, finds the linker used by C++, and builds extensive host/compiler-specific shared-library commands. It parses verbose C++ link output to identify `predep_objects_CXX`, `postdep_objects_CXX`, `predeps_CXX`, `postdeps_CXX`, and `compiler_lib_search_path_CXX`, with overrides for Interix, Linux/Sun C++, and Solaris/Sun C++. It then repeats the PIC, static, `-c -o`, export-symbol, explicit-`-lc`, dynamic-linker, and hardcode-action checks for the C++ tag, storing C++-specific state such as `archive_cmds_CXX`, `lt_prog_compiler_pic_CXX`, `hardcode_action_CXX`, and `with_gnu_ld_CXX`, then restores the saved C compiler/linker state.

After libtool C++ setup, `--with-toolexeclibdir` is normalized and the script computes `toolexecdir` and `toolexeclibdir` from `version_specific_libs`, `with_cross_host`, `target_noncanonical`, `gcc_version`, `MULTISUBDIR`, and `$CC -print-multi-os-directory`.

The iconv block normalizes final prefix/exec-prefix, discovers GNU ld details for `config.rpath`, runs `$ac_aux_dir/config.rpath` to populate rpath variables, and handles `--enable-rpath`, `--with-libiconv-prefix`, and `--with-libiconv-type`. It searches for `libiconv` as shared or static according to `lib_type`, additional prefix directories, `LDFLAGS`, existing libtool flags, `.la` dependency libraries, and hardcode/rpath capabilities. It assembles `LIBICONV`, `LTLIBICONV`, `INCICONV`, and rpath lists while avoiding duplicate flags. Finally it temporarily augments `CPPFLAGS`, checks whether iconv links without or with `LIBICONV`, runs a working-iconv test when possible, defines `HAVE_ICONV` on success, and compiles a POSIX-signature check to decide whether `ICONV_CONST` should be empty or `const`. The chunk ends while emitting `#define ICONV_CONST $iconv_arg1`.

## State and Data

- C libtool state includes compiler flags (`lt_prog_compiler_no_builtin_flag`, `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_prog_compiler_wl`), capability caches (`lt_cv_prog_compiler_*`, `lt_cv_archive_cmds_need_lc`, `lt_cv_dlopen*`, `lt_cv_shlibpath_overrides_runpath`), and generated command templates (`archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `whole_archive_flag_spec`, `export_symbols_cmds`).
- C++ libtool mirrors much of the C state with `_CXX` suffixes and also tracks language-specific dependency objects/libraries (`predep_objects_CXX`, `postdep_objects_CXX`, `predeps_CXX`, `postdeps_CXX`, `compiler_lib_search_dirs_CXX`).
- Global configure state is intentionally mutated and restored around probes: `CC`, `CXX`, `LD`, `GCC`, `GXX`, `CFLAGS`, `CXXFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `prefix`, `exec_prefix`, `libdir`, and `with_gnu_ld`.
- Host identity variables (`host`, `host_os`, `host_cpu`, `host_vendor`, `host_alias`, `target_noncanonical`) drive most case decisions.
- Build-policy state includes `enable_shared`, `enable_static`, `enable_fast_install`, `enable_dlopen`, `enable_dlopen_self`, `enable_dlopen_self_static`, `enable_darwin_at_rpath`, `enable_rpath`, `need_locks`, `can_build_shared`, `hardcode_action`, and `hardcode_action_CXX`.
- Iconv state is accumulated in `LIBICONV`, `LTLIBICONV`, `INCICONV`, `rpathdirs`, `ltrpathdirs`, `names_already_handled`, `names_next_round`, `am_cv_func_iconv`, `am_cv_lib_iconv`, `am_cv_func_iconv_works`, `gl_cv_iconv_nonconst`, and `iconv_arg1`.

## Dependencies

- This section depends on autoconf helper functions and variables defined earlier, including `as_fn_error`, `as_fn_executable_p`, `ac_fn_c_try_link`, `ac_fn_cxx_try_link`, `ac_fn_cxx_try_compile`, `ac_fn_cxx_try_cpp`, `ac_fn_cxx_try_run`, `ac_fn_c_check_func`, `confdefs.h`, `ac_aux_dir`, `am_depcomp`, and many `ac_cv_*` cache variables.
- It uses external tools heavily: `$CC`, `$CXX`, `$CPP`, `$CXXCPP`, `$LD`, `$NM`, `$AR`, `$RANLIB`, `$STRIP`, `$OBJDUMP`, `$SED`, `$GREP`, `$EGREP`, `awk`, `sort`, `uniq`, `diff`, `strings`, `dump`, `objformat`, `ldconfig`, `ln`, `mkdir`, and `rm`.
- Libtool helper variables and shell functions from earlier generated code are referenced in command templates, including `func_echo_all`, `$global_symbol_pipe`, `$lt_NL2SP`, `$Xsed`, `$install_prog`, `$striplib`, `$output_objdir`, `$convenience`, and `$dependency_libs`.
- The Darwin branches depend on `_lt_dar_allow_undefined`, `_lt_dsymutil`, `_lt_dar_export_syms`, `lt_cv_ld_force_load`, `lt_cv_apple_cc_single_mod`, `MACOSX_DEPLOYMENT_TARGET`, and the `--enable-darwin-at-rpath` policy established across earlier and current code.
- The iconv/rpath path depends on `$ac_aux_dir/config.rpath`, `.la` files with `dependency_libs`, final install prefix expansion, and platform hardcode variables computed by libtool/config.rpath.

## Risks and Edge Cases

- The chunk is generated shell with many mutable global variables. Reordering probes can corrupt later tests because several blocks temporarily overwrite `CC`, `LD`, `GCC`, `LIBS`, `LDFLAGS`, `CPPFLAGS`, `prefix`, `exec_prefix`, and `libdir`.
- Several checks compile or link conftests and explicitly abort when `gcc_no_link=yes`; this matters for GCC bootstrap phases where executable linking is intentionally disabled.
- Host-specific linker command templates embed complex quoting and delayed variable expansion. Small quoting changes can alter generated libtool behavior rather than just configure-time behavior.
- The `-c -o` checks and hard-link lock fallback affect parallel build safety. If misdetected, `make -j` can race object output on compilers without reliable `-c -o`.
- Shared-library support can be disabled by linker-version heuristics on AIX, Solaris, SCO, old Linux formats, and unknown hosts. These decisions propagate into `can_build_shared`, `enable_shared`, and fast-install policy.
- Dynamic-loader tests may execute compiled binaries unless cross-compiling. Cross builds record guesses for self-dlopen and iconv behavior, so target correctness depends on conservative host cases.
- Linux runtime path detection reads `/etc/ld.so.conf` and included files from the build host. That is fragile for cross builds or containerized build environments and can influence generated library search paths.
- The iconv search can source `.la` files and recursively process dependency libraries. Bad or stale `.la` metadata can inject incorrect `-L`, `-R`, or library flags into `LIBICONV`/`LTLIBICONV`.
- The working-iconv runtime test encodes known AIX, Solaris, and HP-UX bugs and skips direct execution while cross-compiling, where it guesses based on host OS. Incorrect guesses can leave `HAVE_ICONV` enabled for a broken implementation.
- The chunk ends before the `ICONV_CONST` heredoc is closed, so the visible write is incomplete without the next chunk.

## Unresolved Cross-Chunk References

- Lines before 9116 contain the setup for this libtool probe, including the start of the RTTI/exceptions check, baseline compiler/linker boilerplate variables, and earlier tool discovery.
- Later lines after 17142 complete the `ICONV_CONST` definition and likely continue with additional header, type, function, library, and output-file substitutions.
- The final `libtool` file generation registered here is performed by later `config.status` command handling, not visible in this chunk.
- The generated Makefile substitutions that consume `LIBM`, `LIBICONV`, `LTLIBICONV`, C++ depmode variables, `toolexeclibdir`, and libtool tags are outside this range.
- The source `configure.ac`/m4 macros that generated this shell are not visible here; they are needed to understand which edits should be made manually versus regenerated.
