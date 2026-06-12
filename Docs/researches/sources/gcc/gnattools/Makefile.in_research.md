# Research: sources/gcc/gnattools/Makefile.in

## Purpose

`gnattools/Makefile.in` is the autoconf template that drives building GCC's GNAT tools subset. It orchestrates native, rebuild, and cross-tool flows, prepares the Ada tools build directory, and threads the right compiler/runtime paths into recursive makes.

## Important APIs/Data Structures

- Autoconf-substituted variables such as `SHELL`, `srcdir`, `target`, `host`, `GNATMAKE`, `GNATBIND`, `PICFLAG`, `ADA_CFLAGS`, and `target_noncanonical` parameterize the generated makefile.
- `TOOLS_FLAGS_TO_PASS_NATIVE`, `TOOLS_FLAGS_TO_PASS_RE`, and `TOOLS_FLAGS_TO_PASS_CROSS` are the main configuration bundles passed into recursive `make` invocations.
- `GCC_DIR`, `ftop_srcdir`, `fsrcdir`, `INCLUDES_FOR_SUBDIR`, and `ADA_INCLUDES_FOR_SUBDIR` define where the GNAT tool build locates generated GCC/Ada sources and headers.
- `GENERATED_FILES_FOR_TOOLS` and `TOOLS_TARGET_PAIRS` drive the staging logic for `$(GCC_DIR)/stamp-tools`.
- Major targets are `gnattools`, `gnattools-native`, `regnattools`, `gnattools-cross`, `$(GCC_DIR)/stamp-gnatlib-rts`, and `$(GCC_DIR)/stamp-tools`.

## Control Flow

- The default target `all` delegates to `gnattools`, whose concrete expansion comes from configure via `@default_gnattools_target@`.
- `$(GCC_DIR)/stamp-gnatlib-rts` is a sanity gate: it refuses to proceed if the GNAT runtime stamp file is missing, preventing tool builds against an out-of-date runtime.
- `$(GCC_DIR)/stamp-tools` recreates `../gcc/ada/tools`, symlinks generated Ada source files into it, symlinks target-dependent sources based on `TOOLS_TARGET_PAIRS`, and then touches the stamp.
- `gnattools-native` performs a two-stage recursive build in `$(GCC_DIR)/ada/tools`: first `gnatmake`/`gnatlink`, then `common-tools`.
- `regnattools` rebuilds `gnatmake` and `gnatlink` using already-available tool binaries (`gnatmake-re` and `gnatlink-re`), then rebuilds `common-tools`.
- `gnattools-cross` uses the host GNAT toolchain and host runtime include paths, builds the same two phases, and finally invokes `gnattools-cross-mv` in `$(GCC_DIR)` to relocate or finalize outputs.
- Standard maintenance targets (`distclean`, configure regeneration, phony placeholders for docs/check/install`) follow the usual autoconf makefile pattern.

## Dependencies

- Depends on configure-generated substitutions from `configure` / `config.status`.
- Assumes a populated GCC build tree, especially `../gcc`, `../gcc/ada`, and runtime state such as `stamp-gnatlib-rts`.
- Uses host shell utilities like `pwd`, `grep`, `rm`, `mkdir`, `ln`, and recursive `make`.
- Cross builds derive `RTS_DIR` by parsing `gnatls -v` output, coupling the makefile to external GNAT tool behavior.

## Integration Points

- This makefile bridges the GNAT tools build to the top-level GCC bootstrap by using `../../xgcc`, `../../xg++`, `../../gnatmake`, `../../gnatbind`, and sibling libstdc++ build directories.
- It coordinates with Ada source generation in `../gcc/ada` through the symlink staging performed by `stamp-tools`.
- The distinction among native, rebootstrap, and cross flows mirrors the different toolchain-availability situations that GCC bootstrap must handle.

## Risks

- Path handling is brittle: many variables assume a specific relative layout between `gnattools`, `gcc`, `ada`, and libstdc++ build directories.
- `RTS_DIR` extraction depends on `gnatls -v | grep adalib`, which is shell-fragile and format-sensitive.
- Stamp-based orchestration can hide stale-content issues if the underlying symlinked files change without forcing stamp regeneration.
- Native versus cross behavior is encoded through large quoted variable bundles; small quoting mistakes or substitution changes can be hard to diagnose.
- The file uses symlink creation heavily, so builds on environments with different link semantics may behave differently.

## Test/Build Signals

- The strongest build signals are successful completion of `gnattools-native`, `regnattools`, or `gnattools-cross`, since each drives real recursive tool builds.
- `stamp-gnatlib-rts` provides an explicit preflight failure mode when prerequisites are missing.
- There are no substantive `check`, `installcheck`, `info`, `dvi`, `pdf`, or `html` actions here, so validation is primarily through bootstrap/build success rather than dedicated tests.
