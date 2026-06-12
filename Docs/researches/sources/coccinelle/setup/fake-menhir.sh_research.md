# Research: sources/coccinelle/setup/fake-menhir.sh

## Purpose
- This file is a test/dry-run wrapper that emulates `menhir` interactions.
- It lives in the support layer around Coccinelle rather than in the matching engine itself, so its value comes from orchestration, probing, wrapping, or reporting.

## Important APIs/Data Structures
- External tool surface includes `basename`.

## Control Flow
- Execution is primarily top-down: parse arguments or environment, invoke external tools, and emit generated files or status output.
- The script iterates over file collections or probe candidates, which is where most of the work fan-out happens.

## Dependencies
- Hard dependencies visible in the body include `basename`.
- As a `setup/` asset, it depends on autotools/configure conventions and is expected to run during bootstrap or dependency probing rather than normal semantic patch execution.

## Integration Points
- This file integrates as a test/dry-run wrapper that emulates `menhir` interactions, feeding either test orchestration, configure/bootstrap logic, or result summarization within the Coccinelle subtree.

## Risks
- The control path fails fast on missing tools or unexpected formats, which is helpful for operators but can make partial-progress debugging harder.
- Behavior is tightly coupled to external tool output formats; version drift in those commands can break parsing or detection heuristics.

## Test/Build Signals
- File name `fake-menhir.sh` and location `sources/coccinelle/setup` mark it as support infrastructure rather than engine core logic.
- Visible tool references: `basename`.
