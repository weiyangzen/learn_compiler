# Research: sources/coccinelle/setup/cocci.m4

## Purpose
- This file is a Autoconf macro library specialized for Coccinelle dependency discovery.
- It lives in the support layer around Coccinelle rather than in the matching engine itself, so its value comes from orchestration, probing, wrapping, or reporting.

## Important APIs/Data Structures
- Defines autoconf macros `AC_CHECK_OCAMLVERSION, AC_COCCI_OCAMLPKGDIR, AC_COCCI_OCAMLPKG, AC_REQ_COCCI_STDPKG, AC_COCCI_SET_EXTERNAL_DIR, AC_CHECK_COCCI_EXTPKG, AC_COCCI_INIT_PKG_EMPTY, AC_REQ_COCCI_EXTPKG, AC_COCCI_PYVER, AC_COCCI_FINDTOOL, AC_COCCI_TOOL, AC_COCCI_RUNTIME_CMD` that are consumed from `configure.ac`-style logic.
- External tool surface includes `make, python, python3, ocamlfind, pkg-config, find`.

## Control Flow
- Control flow is declarative: macro expansion or make target selection determines behavior rather than a traditional runtime main loop.

## Dependencies
- Hard dependencies visible in the body include `make, python, python3, ocamlfind, pkg-config, find`.
- Embedded file/path references include `Makefile.c, ocaml.m4`.
- As a `setup/` asset, it depends on autotools/configure conventions and is expected to run during bootstrap or dependency probing rather than normal semantic patch execution.

## Integration Points
- This file integrates as a Autoconf macro library specialized for Coccinelle dependency discovery, feeding either test orchestration, configure/bootstrap logic, or result summarization within the Coccinelle subtree.
- Its explicit path references show the neighboring scripts, test trees, or generated artifacts it expects to cooperate with.

## Risks
- The control path fails fast on missing tools or unexpected formats, which is helpful for operators but can make partial-progress debugging harder.
- Behavior is tightly coupled to external tool output formats; version drift in those commands can break parsing or detection heuristics.
- Bundled build helpers tend to age independently from the host autotools stack, so portability bugs can accumulate if they are not periodically refreshed.

## Test/Build Signals
- File name `cocci.m4` and location `sources/coccinelle/setup` mark it as support infrastructure rather than engine core logic.
- Visible tool references: `make, python, python3, ocamlfind, pkg-config, find`.
- Contains 13 `AC_DEFUN` macros, which is a configure-time build signal.
