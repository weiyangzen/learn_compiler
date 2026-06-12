# Research: sources/automake/m4/maintainer.m4

## Purpose
`maintainer.m4` implements `AM_MAINTAINER_MODE`, giving projects a configure switch that enables or disables maintainer-only rules and dependencies in generated makefiles.

## Important APIs/Data Structures
- Public macro: `AM_MAINTAINER_MODE([DEFAULT-MODE])`.
- Generated conditional: `MAINTAINER_MODE`.
- Substituted variable: `MAINT`, derived from `MAINTAINER_MODE_TRUE`.

## Control Flow
- The macro interprets the optional default mode, defining the opposite option name for help text.
- It emits a configure check, parses `--enable-maintainer-mode`/`--disable-maintainer-mode`, and chooses a default if the user does not specify one.
- It then defines the Automake conditional and substitutes `MAINT`, which makefiles can use to prefix maintainer-only rules.

## Dependencies
- Depends on `AM_CONDITIONAL` from `m4/cond.m4`.
- Uses standard Autoconf messaging and option parsing.
- Consumed during configure generation.

## Integration Points
- Generated `Makefile.in` files typically use `@MAINT@` or `MAINTAINER_MODE` conditionals to guard maintainer rebuild rules.
- Projects that regenerate files only in maintainer mode rely on this macro to avoid requiring extra tools for casual builders.
- Installed as part of the standard Automake macro inventory.

## Risks
- Changing default semantics alters user-facing configure behavior across many projects.
- Because maintainer mode controls rebuild dependencies, mistakes can either hide necessary rebuilds or force unwanted tool requirements on users.
- Unexpected arguments only produce an M4 warning, so typos may be easy to miss.

## Test/Build Signals
- Configure output explicitly reports whether maintainer-specific portions are enabled.
- Generated makefiles should enable or suppress guarded rules consistently with the chosen mode.
- Regression testing should include both enabled and disabled configure invocations.
