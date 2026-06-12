# Research: sources/coccinelle/setup/wrapper-ocamlyacc.sh

## Purpose
- This file is a wrapper around `ocamlyacc` invocations for build instrumentation.
- It lives in the support layer around Coccinelle rather than in the matching engine itself, so its value comes from orchestration, probing, wrapping, or reporting.

## Important APIs/Data Structures
- The main API is the script interface itself: command-line arguments, environment variables, and generated side effects.

## Control Flow
- Execution is primarily top-down: parse arguments or environment, invoke external tools, and emit generated files or status output.
- The script iterates over file collections or probe candidates, which is where most of the work fan-out happens.
- Option parsing gates behavior into multiple modes rather than one fixed action.

## Dependencies
- Embedded file/path references include `parsing_cocci_menhir.ml`.
- As a `setup/` asset, it depends on autotools/configure conventions and is expected to run during bootstrap or dependency probing rather than normal semantic patch execution.

## Integration Points
- This file integrates as a wrapper around `ocamlyacc` invocations for build instrumentation, feeding either test orchestration, configure/bootstrap logic, or result summarization within the Coccinelle subtree.
- Its explicit path references show the neighboring scripts, test trees, or generated artifacts it expects to cooperate with.

## Risks
- The control path fails fast on missing tools or unexpected formats, which is helpful for operators but can make partial-progress debugging harder.

## Test/Build Signals
- File name `wrapper-ocamlyacc.sh` and location `sources/coccinelle/setup` mark it as support infrastructure rather than engine core logic.
- No large internal data model is present; behavior is driven by shell/perl/m4 text and external tools.
