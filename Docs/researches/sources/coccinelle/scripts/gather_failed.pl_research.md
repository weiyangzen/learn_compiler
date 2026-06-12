# Research: sources/coccinelle/scripts/gather_failed.pl

## Purpose
- This file is a collector for failed regression artifacts.
- It lives in the support layer around Coccinelle rather than in the matching engine itself, so its value comes from orchestration, probing, wrapping, or reporting.

## Important APIs/Data Structures
- External tool surface includes `cat`.

## Control Flow
- Execution is primarily top-down: parse arguments or environment, invoke external tools, and emit generated files or status output.
- The script iterates over file collections or probe candidates, which is where most of the work fan-out happens.

## Dependencies
- Hard dependencies visible in the body include `cat`.
- Embedded file/path references include `copyright.txt, //coccinelle.gitlabpages.in, gather_failed.pl`.
- The script assumes a repository layout and current working directory that match its comments or embedded relative paths.

## Integration Points
- This file integrates as a collector for failed regression artifacts, feeding either test orchestration, configure/bootstrap logic, or result summarization within the Coccinelle subtree.
- Its explicit path references show the neighboring scripts, test trees, or generated artifacts it expects to cooperate with.

## Risks
- Use of hard-coded temporary locations can create collisions, stale artifacts, or permission surprises across repeated runs.
- Behavior is tightly coupled to external tool output formats; version drift in those commands can break parsing or detection heuristics.

## Test/Build Signals
- File name `gather_failed.pl` and location `sources/coccinelle/scripts` mark it as support infrastructure rather than engine core logic.
- Visible tool references: `cat`.
