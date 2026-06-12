# Research: sources/automake/lib/Automake/local.mk

## Purpose
Declares the Automake private Perl library payload and the rule for generating `Config.pm` from `Config.in` during the build.

## Important APIs/Data Structures
Defines `perllibdir = $(pkgvdatadir)/Automake`, `dist_perllib_DATA` for the shipped Perl modules, `nodist_perllib_DATA = %D%/Config.pm`, `CLEANFILES += $(nodist_perllib_DATA)`, and `EXTRA_DIST += %D%/Config.in`.

## Control Flow
The `dist_perllib_DATA` list controls which `.pm` files are distributed and installed. The `%D%/Config.pm` rule removes stale outputs, ensures the destination directory exists, runs `$(do_subst)` over `Config.in` into a temporary file, then finalizes the generated file through `$(generated_file_finalize)`. `CLEANFILES` ensures generated `Config.pm` is removed on cleanup.

## Dependencies
Depends on Automake build variables such as `pkgvdatadir`, `MKDIR_P`, `do_subst`, `generated_file_finalize`, `srcdir`, and `Makefile`.

## Integration Points
This fragment is the packaging entry point for every Perl module in the listed subset, including `DisjConditions.pm`, `Variable.pm`, `Rule.pm`, and the smaller utility modules. It also provides the only build rule in this subset for the generated `Config.pm` that `Automake::Options` imports.

## Risks
If `Config.pm` generation fails mid-rule, consumers depending on `Automake::Config` will break. The fragment assumes the surrounding top-level build defines helper macros like `$(do_subst)` and `$(generated_file_finalize)` correctly.

## Test/Build Signals
The presence of `nodist_perllib_DATA`, `CLEANFILES`, and a temp-file finalization pattern signals a standard generated-file workflow. The module list is a concrete build signal for what Automake considers part of its installed private runtime.
