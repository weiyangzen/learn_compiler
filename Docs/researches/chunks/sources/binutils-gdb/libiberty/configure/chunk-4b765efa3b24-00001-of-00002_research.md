## `sources/binutils-gdb/libiberty/configure`

Purpose: generated Autoconf 2.69 driver for `libiberty`, responsible for probing the host/build/target environment, selecting replacement objects, generating `config.h`, `Makefile`, `testsuite/Makefile`, `xhost-mkfrag`, and emitting `config.status`/`config.log`. This chunk shows both generic Autoconf scaffolding and libiberty-specific policy.

Important symbols/configuration:
- Core configure state: `build/host/target`, `cross_compiling`, `srcdir`, `libiberty_topdir`, `ac_aux_dir`.
- User-facing options in `ac_user_opts`: `--with-target-subdir`, `--with-build-subdir`, `--with-cross-host`, `--with-newlib`, `--enable-maintainer-mode`, `--enable-multilib`, `--enable-install-libiberty`, `--enable-largefile`, `--enable-cet`.
- Substitutions in `ac_subst_vars` include ABI/build-sensitive outputs such as `PICFLAG`, `NOASANFLAG`, `CET_HOST_FLAGS`, `AR_PLUGIN_OPTION`, `RANLIB_PLUGIN_OPTION`, `LLVM_CONFIG`, `pexecute`, `target_header_dir`, `INSTALL_DEST`, `HWCAP_CFLAGS`, `ac_libiberty_warn_cflags`.
- Generated config defines cover portability and ABI details: `STDC_HEADERS`, `_FILE_OFFSET_BITS`, `_LARGE_FILES`, `WORDS_BIGENDIAN`, `SIZEOF_*`, `UNSIGNED_64BIT_TYPE`, `HAVE_INTPTR_T`/fallback typedefs, `HAVE_MMAP`, `HAVE_X86_SHA1_HW_SUPPORT`, CET-related flags via make substitutions.
- Replacement-object machinery: `LIBOBJS` is populated either by generic function checks or by host/target presets for `newlib`, MinGW, DJGPP, VxWorks, etc.

Dependencies:
- External helper scripts under the tree: `install-sh`/`install.sh`/`shtool`, `config.guess`, `config.sub`, `move-if-change`.
- Toolchain/program probes: `CC`, `CPP`, `AR`, `RANLIB`, `MAKEINFO`, `PERL`, `grep`, `egrep`, optionally `llvm-config`.
- Relies heavily on compiler/assembler/linker behavior for feature tests: executable/object suffixes, `-c -o`, C89 mode, warning flags, PIC mode, large-file support, endianness, CET, LTO plugin support, SHA intrinsics.

Integration role:
- This is the portability gate for `libiberty` inside larger GCC/binutils-style multi-tree builds. `with_target_subdir`, `with_build_subdir`, `with_cross_host`, and `with_newlib` show it is designed to run both as a native convenience library and as a target-side support library.
- Host-specific make fragment selection (`mh-aix`, `mh-cxux7`, `mh-fbsd21`, `mh-openedition`, `mh-windows`) is appended into `xhost-mkfrag`, then exposed as `host_makefile_frag`.
- `pexecute` backend is selected by host family (`pex-win32`, `pex-djgpp`, `pex-msdos`, `pex-unix`), affecting process-launch behavior across platforms.
- Installation policy switches `INSTALL_DEST` between `libdir` and `tooldir` for cross setups, and `target_header_dir` is only populated when `--enable-install-libiberty` is enabled.

Risks:
- This is generated code; manual edits are fragile and will be overwritten by regenerating from Autoconf inputs.
- Many probes are runtime tests (`ac_fn_c_try_run`); cross builds fall back to guesses or skip checks, so cache values can materially change behavior.
- CET logic is strict on x86 Linux: `--enable-cet` can hard-fail if compiler/assembler/linker/host behavior is insufficient.
- LTO/plugin detection is heuristic and split between clang (`LLVMgold.so`) and GCC (`liblto_plugin.so` family); archive tool compatibility is validated, but mismatched `ar`/`ranlib` setups remain a likely failure point.
- Host-special-casing for `LIBOBJS` is extensive; portability bugs can hide in these preset branches because they bypass normal probing.
- ABI-sensitive outputs such as `WORDS_BIGENDIAN`, type sizes, `intptr_t`/`uintptr_t`, `PICFLAG`, and large-file macros directly affect compiled library behavior.

Study notes:
- Read this as two layers: generic Autoconf helpers (`as_fn_*`, `ac_fn_*`) and libiberty policy blocks starting around option-specific logic.
- The most project-specific areas in this chunk are: multilib/shared/PIC handling, CET and plugin detection, host fragment generation, replacement-function selection, and config-header type/feature definitions.
- `config.log`, `confdefs.h`, `LIBOBJS`, and `temp-frag`/`xhost-mkfrag` are the key artifacts to trace when debugging a configuration mismatch.
- This chunk is only a partial view; it already includes `config.status` generation setup, but the full emitted script and tail-end actions are not visible here.
