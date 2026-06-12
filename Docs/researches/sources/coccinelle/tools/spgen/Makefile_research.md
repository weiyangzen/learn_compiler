# Research: sources/coccinelle/tools/spgen/Makefile

## Purpose
Top-level build wrapper for `spgen`, delegating compilation, installation, cleaning, dependency generation, and optional documentation builds.

## Important APIs/Data Structures
- Targets: `all`, `all.opt`, `world`, `clean`, `install`, `uninstall`, `docs`, `depend`.
- Variables: `COCCIDIR`, `Makefile.config`, `Makefile.local`.

## Control Flow
Most targets print a short banner, then recurse into `source` or `documentation`. `world` composes docs and code builds; `install` and `uninstall` only delegate to `source`.

## Dependencies
Requires the project’s shared make configuration and the subordinate `source` and `documentation` Makefiles.

## Integration Points
Acts as the public entry point for building and installing the `spgen` tool inside the larger Coccinelle build system.

## Risks
Behavior depends on included make fragments and recursive sub-makes. The `world` target is opt-in, so docs are not kept in sync by default.

## Test/Build Signals
Build success is whatever `source`/`documentation` return. `depend` exposes dependency generation for the source subtree.
