# Research: sources/coccinelle/setup/replies.txt

## Purpose
- This file is a canned command/response corpus for fake substitution or wrapper-based configure tests.
- It lives in the support layer around Coccinelle rather than in the matching engine itself, so its value comes from orchestration, probing, wrapping, or reporting.

## Important APIs/Data Structures
- External tool surface includes `python, ocamlfind, pkg-config`.

## Control Flow
- The file is sequential canned data; consumers scan it top-to-bottom looking for matching probe commands and expected reply text.

## Dependencies
- Hard dependencies visible in the body include `python, ocamlfind, pkg-config`.
- As a `setup/` asset, it depends on autotools/configure conventions and is expected to run during bootstrap or dependency probing rather than normal semantic patch execution.

## Integration Points
- Provides deterministic probe answers to setup wrappers, letting configure-time tests run without the real external tools in place.
- The contents clearly align with OCaml, Python, pkg-config, and PCRE checks performed by `setup/*.m4` and wrapper scripts.

## Risks
- Behavior is tightly coupled to external tool output formats; version drift in those commands can break parsing or detection heuristics.

## Test/Build Signals
- File name `replies.txt` and location `sources/coccinelle/setup` mark it as support infrastructure rather than engine core logic.
- Visible tool references: `python, ocamlfind, pkg-config`.
