# Research: sources/coccinelle/debian/rules

## Purpose
Implements the Debian package build recipe for Coccinelle, wiring upstream configure/build/install steps into `debhelper` override targets and adding editor-support packaging steps.

## Important APIs/Data Structures
Important variables include `COCCI_FLAGS`, `CONFIG_FLAGS`, `MAKE_TGT`, `VIM_ADIR`, and `VIM_RDIR`. Operative targets are `override_dh_auto_configure`, `override_dh_auto_build`, `override_dh_auto_install`, `override_dh_auto_clean`, and `override_dh_compress`.

## Control Flow
Debhelper dispatches into the override targets. The rules configure upstream, choose `all` or `all.opt`, build docs with temporary TeXMF directories, stage installation, replace the upstream `spatch` wrapper, relocate binaries, install Vim/Emacs assets, and then clean.

## Dependencies
Depends on `/usr/share/ocaml/ocamlvars.mk`, `dh`, upstream `configure`/`make` targets, documentation toolchain pieces, and editor files under `editors/`.

## Integration Points
This is the main integration layer between upstream Coccinelle and Debian packaging policy, deciding staged paths, wrapper behavior, and shipped editor support.

## Risks
Manual wrapper replacement and binary relocation are sensitive to upstream path changes, and doc builds add environment-dependent failure modes.

## Test/Build Signals
The authoritative signal is a successful `dpkg-buildpackage` or `debuild` run; failures usually surface inside one of the override steps.
