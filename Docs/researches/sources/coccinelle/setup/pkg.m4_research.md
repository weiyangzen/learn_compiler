# Research: sources/coccinelle/setup/pkg.m4

## Purpose
- This file is a pkg-config autoconf macros bundled for configure-time dependency checks.
- It lives in the support layer around Coccinelle rather than in the matching engine itself, so its value comes from orchestration, probing, wrapping, or reporting.

## Important APIs/Data Structures
- Defines autoconf macros `PKG_PROG_PKG_CONFIG, PKG_CHECK_EXISTS, _PKG_SHORT_ERRORS_SUPPORTED, PKG_CHECK_MODULES, PKG_CHECK_MODULES_STATIC, PKG_INSTALLDIR, PKG_NOARCH_INSTALLDIR, PKG_CHECK_VAR` that are consumed from `configure.ac`-style logic.
- External tool surface includes `pkg-config`.

## Control Flow
- Control flow is declarative: macro expansion or make target selection determines behavior rather than a traditional runtime main loop.

## Dependencies
- Hard dependencies visible in the body include `pkg-config`.
- Embedded file/path references include `pkg.m4, netsplit.c, gmail.c`.
- As a `setup/` asset, it depends on autotools/configure conventions and is expected to run during bootstrap or dependency probing rather than normal semantic patch execution.

## Integration Points
- This file integrates as a pkg-config autoconf macros bundled for configure-time dependency checks, feeding either test orchestration, configure/bootstrap logic, or result summarization within the Coccinelle subtree.
- Its explicit path references show the neighboring scripts, test trees, or generated artifacts it expects to cooperate with.

## Risks
- The control path fails fast on missing tools or unexpected formats, which is helpful for operators but can make partial-progress debugging harder.
- Behavior is tightly coupled to external tool output formats; version drift in those commands can break parsing or detection heuristics.
- Bundled build helpers tend to age independently from the host autotools stack, so portability bugs can accumulate if they are not periodically refreshed.

## Test/Build Signals
- File name `pkg.m4` and location `sources/coccinelle/setup` mark it as support infrastructure rather than engine core logic.
- Visible tool references: `pkg-config`.
- Contains 8 `AC_DEFUN` macros, which is a configure-time build signal.
