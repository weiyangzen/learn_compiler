# Chunk Research: chunk_f29bf7ad0298_0002

Source path: `sources/gcc/configure`  
Line range: 9805-18525

## Scope Notes

This chunk is a generated top-level GCC `configure` script segment. It starts in the middle of the host PIE handling that began before line 9805 and ends in the middle of the `OBJDUMP_FOR_TARGET` target-tool probe. The visible logic covers host PIC/shared policy, language selection, target library/module pruning, subconfigure argument synthesis, bootstrap-related Makefile substitutions, build and host tool discovery, linker-plugin probing, and the beginning of target tool discovery.

## APIs And User-Visible Options

The chunk handles or normalizes these configure options and environment inputs:

- `--enable-host-shared`: sets `host_shared`, with Darwin-specific overrides. On x86_64/aarch64 Darwin PIC is mandatory; on other Darwin hosts PIE can force `host_shared=yes`.
- `--enable-libgdiagnostics`: requires `--enable-host-shared` except for MinGW targets.
- `--enable-languages` and deprecated `LANGUAGES`: parse comma/space-separated languages, allow `^language` exclusions, reject disabling `c`, reject disabling `lto` via language syntax, and require a language argument when the option is present.
- `--enable-stage1-languages`: expands `yes` and `all`, validates languages against the potential language list, and augments `stage1_languages`.
- `--enable-objc-gc`, `--enable-algol68-gc`, `--with-target-bdw-gc`, `--with-target-bdw-gc-include`, and `--with-target-bdw-gc-lib`: validate Boehm GC settings when Objective-C or Algol68 GC support is requested.
- Generic `--disable-<component>`: maps configured subdirectory names to `enable_<name>=no` variables and appends matching modules to `noconfigdirs`.
- `--with-gcc-major-version-only`: changes GCC version extraction for tool search directories.
- `--with-build-sysroot`, `--with-debug-prefix-map`, `--with-headers`, and `--with-libs`: set target flags or request sysroot/header/library copies for cross builds.
- `--with-build-config` and `--enable-vtable-verify`: control `BUILD_CONFIG`, bootstrap suffixes, sanitizer/libvtv bootstrap choices, and target library bootstrap lists.
- `--enable-serial-configure`: emits serialized configure dependencies into `serdep.tmp`.
- `--enable-multilib`, `--with-multi-buildlist`, `--with-newlib`, `--enable-target-optspace`, `--enable-shared`, `--enable-year2038`, and `--with-build-time-tools`: influence target subconfigure arguments, target flags, platform checks, and target-tool lookup.

Important environment or precious variables visible here include `CC`, `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `CFLAGS_FOR_TARGET`, `CXXFLAGS_FOR_TARGET`, `CFLAGS_FOR_BUILD`, `CPPFLAGS_FOR_BUILD`, `CXXFLAGS_FOR_BUILD`, `LDFLAGS_FOR_BUILD`, tool variables such as `AR`, `AS`, `LD`, `NM`, `RANLIB`, `STRIP`, `OBJCOPY`, `OBJDUMP`, and target variants such as `CC_FOR_TARGET`, `CXX_FOR_TARGET`, `GCC_FOR_TARGET`, `AR_FOR_TARGET`, `AS_FOR_TARGET`, `LD_FOR_TARGET`, `NM_FOR_TARGET`, `OBJCOPY_FOR_TARGET`, and `OBJDUMP_FOR_TARGET`.

## Control Flow

Host code-generation policy is resolved first. `host_shared` and `host_pie` determine `PICFLAG`, with Darwin cases overriding user input because some Darwin hosts require PIC/PIE. `enable_libgdiagnostics` then consumes `host_shared`, failing early for non-MinGW targets when libgdiagnostics is requested without host shared code.

Rust runtime dynamic-library checks temporarily clear `LIBS`, search for `dlopen` in libc or `-ldl`, and search for `pthread_create` in libc or `-lpthread`. The results are saved as `CRAB1_LIBS`, and failures accumulate in `missing_rust_dynlibs`. `LIBS` is restored before the rest of configure continues.

Language selection is the largest custom decision tree in this chunk. The script reads every `gcc/*/config-lang.in`, building `default_languages`, adding language dependencies, and later deciding whether each language is included, silently unsupported, or a hard error. It distinguishes explicit language requests from `all` and `default`: explicit requests usually produce `as_fn_error` when prerequisites are missing, while `all` often emits warnings and disables the language. This logic handles GNAT for Ada, GDC for D, `cargo` and Rust C-library dependencies for Rust, `--enable-host-shared` for JIT, target-level unsupported language lists, target library enabling/disabling, stage1 language inclusion, and bootstrap target library inclusion.

Directory pruning follows language selection. The script removes `skipdirs` and `noconfigdirs` from `configdirs`, `build_configdirs`, and `target_configdirs`, records readable but unsupported directories in `notsupp`, strips modules without a local `configure`, then adds special cases such as `libiberty-linker-plugin`, shared-host `libiberty`, shared-host `zlib`, and GDB support directories. It warns or errors if requested application directories are all unsupported.

Tool prefix and target flag setup follows. The script derives `gcc_cv_tool_prefix` from `exec_prefix` or `prefix`, builds `gcc_cv_tool_dirs` from installed GCC locations when build equals host and GCC sources exist, handles `with_build_sysroot` and debug prefix maps, and defaults target C/C++ flags to `-g -O2` if unset. It then copies requested cross headers/libraries with `install-sh` and `tar`, chooses target makefile fragments by target triplet, creates a local `.gdbinit`, and compiles a trivial C program with `CC` to ensure the build compiler can produce an executable.

Bootstrap and Makefile-substitution control flow then sets `RPATH_ENVVAR`, `GCC_SHLIB_SUBDIR`, `bootstrap_suffix`, `BUILD_CONFIG`, vtable verification, `bootstrap_target_libs`, `GDB_TK`, and `CONFIGURE_GDB_TK`/`INSTALL_GDB_TK`. It generates `extrasub_build`, `extrasub_host`, and `extrasub_target` sed scripts that remove inactive `@if`/`@unless` Makefile blocks and remove stale recursive `Makefile`s unless recursion is disabled. Serial configure dependencies are written to `serdep.tmp` when requested.

Subconfigure arguments are synthesized by iterating over `ac_configure_args`. The script filters out top-level-only options such as source, build, host, target, cache, and program naming options; escapes single quotes; preserves `--cache-file=/dev/null`; suppresses host-only library location options for build/target subconfigures; adds a normalized `--program-transform-name`; and appends `--silent`, `--disable-option-checking`, and possibly `--disable-year2038`. It then creates `build_configargs`, `host_configargs`, and `target_configargs`, adding cross-host, multilib, newlib, target-specific flags, `configure.tgt` results, VxWorks shared-library defaults, and selected Makefile fragment paths.

The final large section is generated tool discovery. Build tools are probed first (`YACC`, `BISON`, `M4`, `LEX`, `FLEX`, `MAKEINFO`, `EXPECT`, `RUNTEST`), with fallbacks to `missing` or in-tree build products. Host tools are then looked up with the host alias prefix and unprefixed fallback when `build = host`, covering `AR`, `AS`, `DLLTOOL`, `DSYMUTIL`, `LD`, `LIPO`, `NM`, `RANLIB`, `STRIP`, `WINDRES`, `WINDMC`, `OBJCOPY`, `OBJDUMP`, `OTOOL`, and `READELF`. The script probes `CPP`, validates it against both valid and invalid header tests, finds acceptable `GREP`/`EGREP`, detects whether `CC` is Clang, locates LLVM/GCC LTO plugin files, validates `ar --plugin` behavior, and exports `AR_PLUGIN_OPTION`, `NM_PLUGIN_OPTION`, and `RANLIB_PLUGIN_OPTION` when supported.

Target tool discovery begins at line 15187. It validates `--with-build-time-tools` as an absolute path, probes target compilers (`CC_FOR_TARGET`, `CXX_FOR_TARGET`, `GCC_FOR_TARGET`, `GFORTRAN_FOR_TARGET`, `A68_FOR_TARGET`, `GOC_FOR_TARGET`, `GDC_FOR_TARGET`, `GM2_FOR_TARGET`), determines whether `GCC_FOR_TARGET` really preprocesses with `__GNUC__`, then starts path/program resolution for binutils-style target tools. For target binutils, the visible priority is: explicit variable/cache value, `--with-build-time-tools`, `GCC_FOR_TARGET --print-prog-name` in some cross contexts, `gcc_cv_tool_dirs`, prefixed target tool on `PATH`, unprefixed tool when `build = target`, and finally a synthesized fallback name. The chunk ends while this pattern is still processing `OBJDUMP_FOR_TARGET`.

## State Mutations

Major state variables mutated in this chunk include:

- Host build mode: `host_shared`, `PICFLAG`, `gcc_host_pie`, `host_libs_picflag`, `enable_libgdiagnostics`.
- Rust support: `missing_rust_dynlibs`, `CRAB1_LIBS`, temporary `LIBS`.
- Language/module state: `enable_languages`, `disable_languages`, `default_languages`, `new_enable_languages`, `potential_languages`, `missing_languages`, `stage1_languages`, `enable_stage1_languages`, `enabled_target_libs`, `disabled_target_libs`, `bootstrap_target_libs`, `noconfigdirs`, `skipdirs`, `configdirs`, `build_configdirs`, `target_configdirs`, `notsupp`.
- Subconfigure state: `extra_host_args`, `build_configargs`, `host_configargs`, `target_configargs`, `hbaseargs`, `bbaseargs`, `tbaseargs`, `cache_file_option`, `gcc_transform_name`.
- Target flags and paths: `gcc_cv_tool_prefix`, `gcc_cv_tool_dirs`, `SYSROOT_CFLAGS_FOR_TARGET`, `DEBUG_PREFIX_CFLAGS_FOR_TARGET`, `CFLAGS_FOR_TARGET`, `CXXFLAGS_FOR_TARGET`, `FLAGS_FOR_TARGET`, `tooldir`, `build_tooldir`, `target_makefile_frag`, `alphaieee_frag`, `ospace_frag`.
- Bootstrap/Makefile state: `RPATH_ENVVAR`, `GCC_SHLIB_SUBDIR`, `bootstrap_suffix`, `BUILD_CONFIG`, `enable_vtable_verify`, `bootstrap_fixincludes`, `GDB_TK`, `CONFIGURE_GDB_TK`, `INSTALL_GDB_TK`, `extrasub_build`, `extrasub_host`, `extrasub_target`, `serialization_dependencies`.
- Tool state: build tools (`YACC`, `BISON`, `M4`, `LEX`, `FLEX`, `MAKEINFO`, `EXPECT`, `RUNTEST`), host tools (`AR`, `AS`, `LD`, `NM`, etc.), plugin state (`CPP`, `GREP`, `EGREP`, `LLVM_CONFIG`, `PLUGIN_FILE`, `PLUGIN_OPTION`, `AR_PLUGIN_OPTION`, `NM_PLUGIN_OPTION`, `RANLIB_PLUGIN_OPTION`), and target tools up through `OBJDUMP_FOR_TARGET`.

The script also creates or removes files as configure side effects: temporary `conftest*` files, copied header/library directories recorded with `COPIED`, a generated top-level `.gdbinit`, stale recursive `Makefile`s, `serdep.tmp`, and temporary grep/egrep test files.

## Dependencies

This chunk depends heavily on variables and shell functions established earlier in the generated script, including `host`, `target`, `build`, `srcdir`, `prefix`, `exec_prefix`, `target_noncanonical`, `host_noncanonical`, `target_alias`, `host_alias`, `ac_configure_args`, `ac_default_prefix`, `ac_aux_dir`, `PWDCMD`, `PATH_SEPARATOR`, `ac_executable_extensions`, `as_fn_error`, `as_fn_executable_p`, `as_fn_arith`, `ac_fn_c_try_link`, `ac_fn_c_try_cpp`, `as_echo`, `as_echo_n`, and compiler detection state such as `ac_cv_c_compiler_gnu`.

Repository/source dependencies include `gcc/BASE-VER`, `gcc/*/config-lang.in`, `gcc/configure.tgt`, `install-sh`, `contrib/compare-debug`, target and host subdirectory `configure` scripts, optional `.gdbinit`, newlib/libgloss/winsup directories, and build-tree tools when the relevant packages are built in-tree.

External tool dependencies include the configured C compiler, shell utilities (`sed`, `grep`, `egrep`, `tar`, `diff`, `mv`, `cp`, `chmod`, `rm`, `cat`, `pwd`), language-generation tools (`bison`, `yacc`, `m4`, `flex`, `makeinfo`), test tools (`expect`, `runtest`), host binutils, target binutils, LLVM `llvm-config`, and GCC/Clang LTO plugin files.

## Risks And Edge Cases

- The chunk starts after host PIE option parsing began, so the full precedence among `--enable-host-pie`, platform defaults, and Darwin mandatory PIE must be checked in the previous chunk.
- Language dependency errors are delayed. A language with an explicitly disabled dependency may not fail until the later inclusion pass decides that the language is still enabled.
- Many list operations are string-based (`sed`, `grep`, comma-delimited and space-delimited lists). Language or directory names with unexpected separators would break assumptions, though GCC module names are controlled.
- `config-lang.in` fragments are sourced into the current shell after temporarily changing `srcdir`; any fragment can mutate global configure state beyond the variables this chunk expects.
- Explicit language requests generally produce hard errors when prerequisites are missing, while `all` and `default` can silently or warning-only disable languages. This is user-visible and can surprise callers expecting `all` to mean all possible front ends.
- Rust support combines several independent gates: `dlopen`, pthreads, cargo availability, Canadian-cross restrictions, target support, and target libstdc++ availability. A later chunk may further alter Rust target libraries after this chunk.
- `--with-headers` and `--with-libs` copy directories using tar and trust users to handle symlinks. Existing `COPIED` markers suppress repeated copies only when the marker exactly matches the source path.
- The trivial compiler test only verifies that `CC` can create an executable, not that the executable can run, which is intentional for cross builds but can hide runtime loader problems.
- Build-config auto-detection mutates `BUILD_CONFIG` based on `contrib/compare-debug`; missing or incompatible tools can silently disable `bootstrap-debug`.
- The subconfigure argument filter is quoting-sensitive because it reconstructs shell words from `ac_configure_args` using `eval "set -- ..."`.
- Target `FLAGS_FOR_TARGET` embeds make-time variables such as `$$r`, `$$s`, and `$(TARGET_SUBDIR)`. Incorrect quoting or later Makefile substitution can alter search paths.
- Tool probes cache aggressively in `ac_cv_*` variables and honor environment overrides. A stale cache can bypass PATH searches and preserve an inappropriate tool.
- The host plugin probe may mutate `AR` while trying to validate LTO plugin support, and then derives plugin options for `AR`, `NM`, and `RANLIB` based on `--help` output.
- Target-tool discovery has several fallback layers. In cross or Canadian-cross builds, an unprefixed fallback can be wrong if `ncn_target_tool_prefix`, `gcc_cv_tool_dirs`, or `--with-build-time-tools` is not set correctly.
- The chunk ends during `OBJDUMP_FOR_TARGET` resolution, so the final fallback assignment and subsequent target tool probes are outside this report.

## Unresolved Cross-Chunk References

- The preceding chunk defines the beginning of host PIE handling, initial `configdirs`/`target_configdirs`/`skipdirs`/`noconfigdirs`, bootstrap defaults, `enable_lto`, `build_lto_plugin`, `enable_as_accelerator_for`, `have_gnat`, `have_gdc`, `have_cargo`, `unsupported_languages`, `appdirs`, `is_cross_compiler`, `use_gnu_as`, `use_gnu_ld`, `use_included_zlib`, `enable_bootstrap`, `enable_pgo_build`, and many target triplet variables used here.
- Later chunks consume the `*_configargs`, `extrasub_*`, `serialization_dependencies`, `FLAGS_FOR_TARGET`, tool variables, plugin options, and module lists to generate `Makefile`, emit substitutions, continue target-tool discovery, and perform final configure output.
- The target-tool sequence continues beyond line 18525. At minimum, the completion of `OBJDUMP_FOR_TARGET` and likely additional tools such as `RANLIB_FOR_TARGET`, `READELF_FOR_TARGET`, `STRIP_FOR_TARGET`, and related defaults must be checked in the next chunk.
- The final meaning of language and module pruning depends on later Makefile generation and on per-subdirectory configure scripts, especially for libstdc++, libgcc, libgrust, libsanitizer, newlib, libgloss, and GDB-related directories.
