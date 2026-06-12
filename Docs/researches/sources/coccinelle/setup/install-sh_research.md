# Research: sources/coccinelle/setup/install-sh

## Purpose
- This file is a portable installation helper bundled from automake tooling.
- It lives in the support layer around Coccinelle rather than in the matching engine itself, so its value comes from orchestration, probing, wrapping, or reporting.

## Important APIs/Data Structures
- External tool surface includes `make, sed, mv, rm, mkdir, basename, dirname`.

## Control Flow
- Execution is primarily top-down: parse arguments or environment, invoke external tools, and emit generated files or status output.
- The script iterates over file collections or probe candidates, which is where most of the work fan-out happens.
- Option parsing gates behavior into multiple modes rather than one fixed action.

## Dependencies
- Hard dependencies visible in the body include `make, sed, mv, rm, mkdir, basename, dirname`.
- Embedded file/path references include `mit/util/scripts/install.sh, xc/config/util/install.sh, install.sh`.
- As a `setup/` asset, it depends on autotools/configure conventions and is expected to run during bootstrap or dependency probing rather than normal semantic patch execution.

## Integration Points
- This file integrates as a portable installation helper bundled from automake tooling, feeding either test orchestration, configure/bootstrap logic, or result summarization within the Coccinelle subtree.
- Its explicit path references show the neighboring scripts, test trees, or generated artifacts it expects to cooperate with.

## Risks
- Behavior is tightly coupled to external tool output formats; version drift in those commands can break parsing or detection heuristics.
- Bundled build helpers tend to age independently from the host autotools stack, so portability bugs can accumulate if they are not periodically refreshed.

## Test/Build Signals
- File name `install-sh` and location `sources/coccinelle/setup` mark it as support infrastructure rather than engine core logic.
- Visible tool references: `make, sed, mv, rm, mkdir, basename, dirname`.
