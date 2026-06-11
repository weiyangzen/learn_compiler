# Research: sources/binutils-gdb/sim/Makefile.am

Source group: `group-000592-443e5ac5351b`
Grouped report: `Docs/researches/groups/group-000592-443e5ac5351b_research.md`

## `sources/binutils-gdb/sim/Makefile.am`
- Purpose: Automake top-level build script for the `sim/` subtree, orchestrating common code, generated includes, per-architecture local make fragments, and install/uninstall rules.
- Important symbols/config: `AUTOMAKE_OPTIONS`, `ACLOCAL_AMFLAGS`, `SIM_PRIMARY_TARGET`, placeholder aggregate vars (`pkginclude_HEADERS`, `noinst_LIBRARIES`, etc.), `AM_CFLAGS`, `AM_CPPFLAGS`, `SIM_COMPILE`, `nltvals`, and conditional `include .../local.mk` blocks keyed by `SIM_ENABLE_ARCH_*`.
- Dependencies/integration: depends on Automake/Libtool/DejaGnu, gnulib include fragments, `bfd/development.sh`, and arch-specific `local.mk` files. When `ENABLE_SIM`, it exports `include/sim/callback.h` and `include/sim/sim.h`.
- Risks: actual build graph is distributed across many included `local.mk` files, so behavior is non-local; custom cleanup/dependency rules must stay aligned with Automake; install naming logic for `run`/`libsim` varies by `SIM_PRIMARY_TARGET` and enabled architectures.
- Study notes: read this as the dispatcher: `common/local.mk`, `igen/local.mk`, `testsuite/local.mk`, then enabled arch `local.mk` files define the real per-target objects and artifacts.
