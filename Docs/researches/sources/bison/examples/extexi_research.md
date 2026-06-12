# Research: sources/bison/examples/extexi

## Purpose
This Perl script extracts code examples from the Texinfo manual into real example source files. Its purpose is to keep the manual as the canonical source for many tutorial examples while still producing buildable files in the examples tree.

## Important APIs/Data Structures
Important interfaces are the `normalize`, `message`, `file_wanted`, and `process` subs; the `@comment file: ...` convention that maps example blocks to output files; the `--synclines` option; and the `%file` in-memory map keyed by destination path and block number. `normalize` is the core text-transformation routine.

## Control Flow
The script parses command-line arguments into input Texinfo files and a wanted-file list, then `process` scans each input looking for `@comment file:` markers followed by `@example` blocks. Matching blocks are normalized, optionally annotated with `#line`, accumulated by block number, and finally written into output files under their declared paths.

## Dependencies
It depends on Perl modules `File::Basename`, `File::Path`, and `IO::File`, plus the Texinfo markup conventions used by the Bison manual. The output layout also assumes the current working directory is appropriate for creating the extracted files.

## Integration Points
This file integrates directly with `sources/bison/examples/local.mk`, which invokes it as part of the `extracted.stamp` workflow, and indirectly with example fragments like `mfcalc/local.mk` and `rpcalc/local.mk` that consume extracted tutorial sources. It is the bridge from documentation source to build inputs.

## Risks
The main risk is format sensitivity: small changes in Texinfo markup, comment syntax, or example grouping can silently change extraction results or reorder blocks. Because it writes real source files, bad normalization can propagate immediately into the build.

## Test/Build Signals
Signals include generated source files, optional `#line` directives when `--synclines` is enabled, and the `GEN`/`SKIP` status messages printed once per file. The script's existence under `dist_noinst_SCRIPTS` also signals it is part of the build workflow, not merely a helper.
