# Research: sources/autoconf/lib/autoconf/autoconf.m4

## Purpose
`autoconf.m4` is the macro-loader driver for Autoconf. It assembles the core macro library and restores non-prefixed GNU M4 builtins for user compatibility.

## Important APIs/Data Structures
Its important surface is the ordered set of `m4_include` directives for subsystem files such as `autoupdate.m4`, `autoscan.m4`, `general.m4`, `lang.m4`, `c.m4`, `erlang.m4`, and `a68.m4`. It also redefines `m4_copy` temporarily and recreates aliases like `ifelse`, `patsubst`, and `regexp`, plus warning-producing compatibility wrappers for `m4_patsubst` and `m4_regexp`.

## Control Flow
Expansion begins by including the macro files that make up Autoconf's language, header, function, and status subsystems. After the library is loaded, it temporarily simplifies `m4_copy`, reintroduces historical unprefixed M4 builtins by copying definitions from their `m4_` names, restores `m4_copy`, and finally defines warning wrappers for semi-obsolete `m4_patsubst` and `m4_regexp`.

## Dependencies
This file depends entirely on GNU M4/M4sugar facilities and on the presence of the included macro files. The comments explicitly avoid `acsite.m4` and local `aclocal.m4` inclusion during freezing/bootstrap.

## Integration Points
It is the macro entrypoint referenced by `AC_CONFIG_SRCDIR([lib/autoconf/autoconf.m4])` in the project's own `configure.ac`. Any `autoconf` run effectively starts from this include graph to get the full macro vocabulary.

## Risks
Ordering matters: included files provide obsolete aliases and language definitions consumed by later files. The compatibility restoration logic around primitive builtins is subtle because pushdef-stack behavior can break generic `m4_copy`.

## Test/Build Signals
Successful macro freezing/loading is the primary signal. User-visible clues include warnings when deprecated helper names `m4_patsubst` or `m4_regexp` are expanded and availability of the full language-support include set during `autoconf` runs.
