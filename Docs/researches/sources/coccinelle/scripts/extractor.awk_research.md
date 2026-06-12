# Research: sources/coccinelle/scripts/extractor.awk

## Purpose
- This file is a awk-based text extractor for structured snippet harvesting.
- It lives in the support layer around Coccinelle rather than in the matching engine itself, so its value comes from orchestration, probing, wrapping, or reporting.

## Important APIs/Data Structures
- External tool surface includes `wc`.

## Control Flow
- Execution is primarily top-down: parse arguments or environment, invoke external tools, and emit generated files or status output.

## Dependencies
- Hard dependencies visible in the body include `wc`.
- The script assumes a repository layout and current working directory that match its comments or embedded relative paths.

## Integration Points
- This file integrates as a awk-based text extractor for structured snippet harvesting, feeding either test orchestration, configure/bootstrap logic, or result summarization within the Coccinelle subtree.

## Risks
- Behavior is tightly coupled to external tool output formats; version drift in those commands can break parsing or detection heuristics.

## Test/Build Signals
- File name `extractor.awk` and location `sources/coccinelle/scripts` mark it as support infrastructure rather than engine core logic.
- Visible tool references: `wc`.
