# Research: sources/coccinelle/scripts/extractor_README.pl

## Purpose
- This file is a README-oriented extractor that turns embedded examples into generated outputs.
- It lives in the support layer around Coccinelle rather than in the matching engine itself, so its value comes from orchestration, probing, wrapping, or reporting.

## Important APIs/Data Structures
- External tool surface includes `grep, perl, wc, cat`.

## Control Flow
- Execution is primarily top-down: parse arguments or environment, invoke external tools, and emit generated files or status output.
- The script iterates over file collections or probe candidates, which is where most of the work fan-out happens.

## Dependencies
- Hard dependencies visible in the body include `grep, perl, wc, cat`.
- Embedded file/path references include `copyright.txt, //coccinelle.gitlabpages.in, w+.cocci`.
- The script assumes a repository layout and current working directory that match its comments or embedded relative paths.

## Integration Points
- This file integrates as a README-oriented extractor that turns embedded examples into generated outputs, feeding either test orchestration, configure/bootstrap logic, or result summarization within the Coccinelle subtree.
- Its explicit path references show the neighboring scripts, test trees, or generated artifacts it expects to cooperate with.

## Risks
- Behavior is tightly coupled to external tool output formats; version drift in those commands can break parsing or detection heuristics.

## Test/Build Signals
- File name `extractor_README.pl` and location `sources/coccinelle/scripts` mark it as support infrastructure rather than engine core logic.
- Visible tool references: `grep, perl, wc, cat`.
