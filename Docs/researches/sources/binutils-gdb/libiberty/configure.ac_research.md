# Research: sources/binutils-gdb/libiberty/configure.ac

Source group: `group-000522-643f70d825b0`
Grouped report: `Docs/researches/groups/group-000522-643f70d825b0_research.md`

## `sources/binutils-gdb/libiberty/configure.ac`
- **Purpose:** Autoconf entrypoint for `libiberty`; probes host/compiler capabilities, decides which replacement objects libiberty must build, and emits `config.h`, `Makefile`, `testsuite/Makefile`, plus host fragment wiring via `xhost-mkfrag`.
- **Important configuration/symbols:** `with_target_subdir`, `with_build_subdir`, `with_cross_host`, `with_newlib`, `--enable-multilib`, `--enable-install-libiberty`, `MAINT/NOTMAINT`, `MAKEINFO/BUILD_INFO`, `AR_PLUGIN_OPTION`, `RANLIB_PLUGIN_OPTION`, `PICFLAG`, `NOASANFLAG`, `CET_HOST_FLAGS`, `INSTALL_DEST`, `pexecute`.
- **Dependency/probe surface:** uses GCC/binutils-local m4 macros (`GCC_NO_EXECUTABLES`, `CLANG_PLUGIN_FILE`, `GCC_PLUGIN_OPTION`, `ACX_PROG_CC_WARNING_OPTS`, `GCC_PICFLAG`, `GCC_CET_HOST_FLAGS`, `GCC_CHECK_ASSEMBLER_HWCAP`, libiberty-specific `libiberty_*` macros), standard Autoconf feature tests, and host-specific fragments under `libiberty/config/`.
- **Integration role:** central portability policy for libiberty. It decides when to `AC_LIBOBJ` fallback implementations, which `HAVE_*` macros consumers compile against, whether shared/PIC builds are enabled, and where target installs land in cross builds.
- **Risks:** very branchy host logic; behavior differs substantially for `newlib`, MinGW, DJGPP, VxWorks, Android, HP-UX, etc. Some logic depends on compile/link probes and can drift from modern toolchains. `AC_TRY_COMPILE`/legacy autoconf idioms make maintenance harder. Generated `xhost-mkfrag` and multilib re-entry are easy to break.
- **Study notes:** follow the control flow in three passes: build layout/topdir resolution, toolchain/shared-lib setup, then replacement-function selection. The large `funcs`/`checkfuncs` lists are the contract for what libiberty may provide.
