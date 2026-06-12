# Research: sources/gcc/libffi/include/Makefile.in

## Purpose
This is the generated makefile template for libffi's `include/` directory. It translates the concise Automake declarations into concrete rules for generating `ffi.h`, tracking dependencies, and installing or uninstalling the public header set.

## Important APIs/Data Structures
Key variables are `HEADERS`, `noinst_HEADERS`, `toollibffi_HEADERS`, `toollibffidir`, `CONFIG_CLEAN_FILES`, and the Automake helper macros like `am__base_list` and `am__uninstall_files_from_dir`. Important targets are `ffi.h`, `install-toollibffiHEADERS`, `uninstall-toollibffiHEADERS`, `all-am`, and `installdirs`.

## Control Flow
The file first defines the generated environment inherited from `configure`, then declares refresh rules for `Makefile`, `configure`, and `aclocal.m4` in maintainer mode. It generates `ffi.h` through `config.status`, exposes header installation and removal targets, and includes the usual Automake tag/index helper targets. The operational path for this directory is effectively `all-am` to materialize headers, then `install-toollibffiHEADERS` to publish them.

## Dependencies
It depends on `configure`, `config.status`, `ffi.h.in`, Automake helper macros, and `@...@` substitutions supplied by configure. Installation depends on the computed GCC version and target alias inherited from the wider GCC/libffi build.

## Integration Points
This file implements the header contract declared in `Makefile.am`. The backend selected through `include/ffitarget.h` and the generated `include/ffi.h` are both surfaced here as installable artifacts for downstream compilation.

## Risks
Because it is generated, manual edits are unstable and will be overwritten by Automake regeneration. The install path is target/version-specific and nested under GCC, so packaging or standalone consumers that expect a flatter include layout can easily drift from what this makefile actually installs.

## Test/Build Signals
Good signals are successful `config.status` regeneration of `ffi.h`, `make all` leaving `HEADERS` present, and `make install` creating the computed `$(DESTDIR)$(toollibffidir)` directory and copying exactly `ffi.h` and `ffitarget.h`. `distclean` removing `ffitarget.h` is another clue that this file is expected to be regenerated rather than source-controlled.
