# Research: sources/flex/Makefile.am

## Purpose
This is the top-level Automake manifest for flex. It defines distributed documentation, subdirectories, helper maintenance targets, and convenience wrappers for building/installing just the `libfl` runtime library.

## Important APIs/data structures
- `SUBDIRS` drives traversal into `src`, `doc`, `examples`, `po`, `tests`, and `tools`.
- `dist_doc_DATA`, `EXTRA_DIST`, and `dist_noinst_SCRIPTS` define release contents.
- Custom phony targets: `libfl`, `install-libfl`, `uninstall-libfl`, `clean-libfl`, `ChangeLog`, `indent`, and `lint`.

## Control flow
- Normal builds descend through subdirectories in the listed order.
- Convenience `libfl` targets cd into `src` and invoke narrowly scoped libtool/pkg-config install rules.
- `ChangeLog` is generated only when the source tree is a git checkout.
- `install-exec-hook` adds the `flex++` symlink after installation.

## Dependencies
- Depends on Automake/libtool conventions.
- Depends on `tools/git2cl`, shellcheck, and subdirectory Makefiles.

## Integration points
- Coordinates source builds with the more detailed rules in `src/Makefile.am`.
- Drives examples, translations, tests, and documentation as first-class parts of the project.

## Risks
- Shell-based recursive wrappers can hide failures or environment mismatches if subdirectory assumptions change.
- The `ChangeLog` target depends on git metadata being present in developer checkouts but not release tarballs.

## Test/build signals
- The presence of `lint` and `indent` targets shows maintainers keep style tooling in the build surface.
- Shipping docs and scripts through `dist_*` variables indicates release composition is curated here, not left implicit.
