# Research: sources/coccinelle/python/coccilib/Makefile

## Purpose
Provides minimal build and cleanup rules for the `coccilib` Python package subtree.

## Important APIs/Data Structures
Includes shared config files, defines empty `all`, `all.opt`, and `depend` targets, and a `clean` rule that recurses into subdirectories and deletes Python cache artifacts.

## Control Flow
The file conditionally includes configuration, exposes no-op build targets, then performs cleanup with a shell loop over `$(MAKESUBDIRS)` plus removal of `__pycache__` and `*.pyc`. `distclean` delegates to `clean`.

## Dependencies
Depends on `../../Makefile.config`, `../../Makefile.local`, and `../../Makefile.common`.

## Integration Points
It integrates the Python helper package into the broader build system primarily through cleanup behavior rather than compilation.

## Risks
The real behavior depends on `$(MAKESUBDIRS)` being set externally. The no-op build targets mean packaging or installation expectations must be handled elsewhere.

## Test/Build Signals
Useful signal is whether cleanup succeeds without missing-directory issues; there is little local build behavior to validate.
