# Research: sources/gcc/libada/Makefile.in

## Purpose
This makefile template drives building, installing, and cleaning the GCC Ada runtime library (`libada`) in a multilib-aware tree. It is configure-substituted and delegates most real compilation work into `gcc/ada`.

## Important APIs/Data Structures
The main targets are `all`, `libada`, `gnatlib`, `gnatlib-shared`, `gnatlib-sjlj`, `gnatlib-zcx`, `osconstool`, `install-libada`, `install`, and the various clean targets. Important variables include multilib controls (`MULTISRCTOP`, `MULTIBUILDTOP`, `MULTISUBDIR`, `MULTIDO`, `MULTICLEAN`), toolchain/build metadata (`SHELL`, `srcdir`, `libdir`, `target`, `toolexeclibdir`), runtime paths (`GCC_DIR`, `ADA_RTS_DIR`, `libsubdir`), and the large `LIBADA_FLAGS_TO_PASS` bundle that forwards target-sensitive settings into recursive `make` invocations.

## Control Flow
`all` builds `libada` through the multilib driver. The concrete `gnatlib*` targets first ensure `osconstool` and `$(GCC_DIR)/ada/Makefile` exist, then invoke recursive `make` in `gcc/ada`, stamp success with `stamp-libada`, and refresh `adainclude`/`adalib` symlink or copy trees from `ADA_RTS_DIR`. Installation delegates to `install-gnatlib` in the same subtree and then fans out across multilib variants with `MULTIDO`. Cleaning uses `MULTICLEAN`, and regeneration rules rebuild `Makefile` and `configure` through `config.status` and `autoconf`.

## Dependencies
This template depends on configure substitutions, the top-level multilib framework, `gcc/ada/Makefile`, the `get_gcc_base_ver` helper, and recursive make support. It also depends on shell utilities and the semantics of `LN_S`, including a special branch when `LN_S` is actually `cp -p`.

## Integration Points
The file is a coordination point between top-level GCC build orchestration and the Ada runtime sub-build. It passes target C flags, PIC flags, threading mode, trace mode, installation paths, and multilib flags into the `gcc/ada` subtree while exporting generated runtime headers/libs back as `adainclude` and `adalib`.

## Risks
The build relies on recursive make and configure substitution, so path or variable mismatches can break the handoff to `gcc/ada`. The `stamp-libada` optimization can mask partial state if outputs are deleted without clearing the stamp. The `adainclude`/`adalib` refresh logic depends on `LN_S_RECURSIVE`, which changes semantics between symlink-like and copy-like configurations.

## Test/Build Signals
This file is full of build signals: explicit multilib drivers, phony install/clean targets, the `stamp-libada` sentinel, and configure regeneration dependencies. Useful verification includes multilib fan-out, successful recursive target invocation, correct runtime tree refresh, and `distclean` removal of `Makefile`, `config.status`, and `config.log`.
