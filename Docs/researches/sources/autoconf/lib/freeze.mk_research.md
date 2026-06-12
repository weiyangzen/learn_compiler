# Research: sources/autoconf/lib/freeze.mk

## Purpose
This makefile fragment defines how Autoconf’s `.m4` source libraries are frozen into `.m4f` artifacts with `autom4te`, and it centralizes shared dependency lists and tag-generation helpers for M4 sources. It is infrastructure for maintainers rather than an end-user runtime component.

## Important APIs/data structures
- `AUTOM4TE_CFG = lib/autom4te.cfg`: points freezing logic at the generated Autom4te configuration file.
- `MY_AUTOM4TE`: wrapper command line that invokes the in-tree `bin/autom4te` with explicit library search paths and `autom4te_perllibdir`.
- Suffix rule `.m4.m4f`: the core transformation rule from source macros to frozen macro bundles.
- Dependency aggregates:
  - `m4f_dependencies`
  - `m4sugar_m4f_dependencies`
  - `m4sh_m4f_dependencies`
  - `autotest_m4f_dependencies`
  - `autoconf_m4f_dependencies`
- Tag-generation settings:
  - `ETAGS_FOR_M4`
  - `ETAGS_FOR_M4SUGAR`
  - `ETAGS_FOR_AUTOCONF`
- `check-forbidden-patterns`: maintenance target that greps selected files for disallowed text patterns.

## Control flow
The `.m4.m4f` suffix rule is the main execution path. It creates the destination directory, derives a language name from the stem, special-cases `autoconf` to `autoconf-without-aclocal-m4`, and then runs `$(MY_AUTOM4TE) --language=$$lang --freeze --output=$@`. Comments explain an invariant for frozen files: with diversions disabled, processing should produce no output besides comments and blank lines, so any output during freezing indicates malformed M4 structure.

The remainder of the file is declarative. It builds dependency sets from common roots outward: M4sugar depends on `m4sugar.m4` plus `autoconf_version.m4`; M4sh extends that; Autotest extends M4sh with `autotest.m4`, `general.m4`, and `specific.m4`; Autoconf extends M4sh with the full macro library tree. `check-forbidden-patterns` then acts as a validation pass over a caller-supplied file list and pattern list, failing the build if matches are found.

## Dependencies
- Requires GNU make features such as suffix rules and multiline variable definitions.
- Depends on the in-tree `bin/autom4te` program, Perl support under `lib`, and the generated `lib/autom4te.cfg`.
- Uses standard shell tools: `sed`, `grep`, `rm`, `mkdir`, and shell conditionals.
- Intended to be included by a higher-level makefile fragment such as `sources/autoconf/lib/local.mk`, which supplies actual targets and file lists.

## Integration points
- `sources/autoconf/lib/local.mk` consumes the dependency variables and helper targets defined here to declare concrete frozen outputs like `lib/autotest/autotest.m4f` and `lib/autoconf/autoconf.m4f`.
- The file indirectly covers the listed source macros in `lib/m4sugar`, `lib/autotest`, and `lib/autoconf` by placing them in the dependency graph for frozen distribution artifacts.
- `ETAGS_FOR_*` variables are picked up by tag-generation rules elsewhere through `ETAGS_ARGS`.

## Risks
- The `.m4.m4f` rule assumes language names can be derived from path stems with a simple basename extraction plus one `autoconf` special case; future language additions could need more mapping logic.
- Because dependency computation is handwritten rather than discovered from `autom4te`, omissions can leave frozen files stale after source changes.
- The forbidden-pattern check relies on caller-populated variables and raw grep patterns, so false positives or missing files are possible if upstream fragments are inconsistent.
- The wrapper intentionally bypasses `AUTOM4TE` from the environment to avoid `maint.mk` independence checks; changing that contract would alter maintainer workflows.

## Test/build signals
- The `.m4.m4f` rule itself is a build signal: successful freezing validates that the source macros expand cleanly in freeze mode.
- `check-forbidden-patterns` is an explicit maintenance gate used by `check-local` in `sources/autoconf/lib/local.mk`.
- Dependency variables from this file are referenced directly by targets in `local.mk`, so rebuild behavior of frozen M4 libraries is the main integration-level verification.
