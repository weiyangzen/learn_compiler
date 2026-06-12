# Research: sources/coccinelle/setup/fake-subst.sh

## Purpose
- This file is a scriptable substitution/probe emulator for configuration tests.
- It lives in the support layer around Coccinelle rather than in the matching engine itself, so its value comes from orchestration, probing, wrapping, or reporting.

## Important APIs/Data Structures
- Named entry points include `ocamllibdir, pythonprefix, pythonversion, pythonexists, pythoncflags, pythonlibs, checkpcre`.
- External tool surface includes `grep, sed, python, ocamlc, pkg-config, dirname`.

## Control Flow
- Execution is organized around helper routines such as `ocamllibdir, pythonprefix, pythonversion, pythonexists, pythoncflags, pythonlibs` plus a top-level argument/environment setup block.
- The script iterates over file collections or probe candidates, which is where most of the work fan-out happens.

## Dependencies
- Hard dependencies visible in the body include `grep, sed, python, ocamlc, pkg-config, dirname`.
- Embedded file/path references include `/replies.txt, /tmp/queries.txt, /Python.h, /usr/include/pcre2.h, fake-subst.sh`.
- As a `setup/` asset, it depends on autotools/configure conventions and is expected to run during bootstrap or dependency probing rather than normal semantic patch execution.

## Integration Points
- This file integrates as a scriptable substitution/probe emulator for configuration tests, feeding either test orchestration, configure/bootstrap logic, or result summarization within the Coccinelle subtree.
- Its explicit path references show the neighboring scripts, test trees, or generated artifacts it expects to cooperate with.

## Risks
- Use of hard-coded temporary locations can create collisions, stale artifacts, or permission surprises across repeated runs.
- The control path fails fast on missing tools or unexpected formats, which is helpful for operators but can make partial-progress debugging harder.
- Behavior is tightly coupled to external tool output formats; version drift in those commands can break parsing or detection heuristics.

## Test/Build Signals
- File name `fake-subst.sh` and location `sources/coccinelle/setup` mark it as support infrastructure rather than engine core logic.
- Visible tool references: `grep, sed, python, ocamlc, pkg-config, dirname`.
- Contains 7 named helper routine(s), indicating a nontrivial control surface.
