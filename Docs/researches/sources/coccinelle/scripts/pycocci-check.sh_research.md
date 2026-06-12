# Research: sources/coccinelle/scripts/pycocci-check.sh

## Purpose
- This file is a loop over pycocci tests invoking the proof-cleaning tool.
- It lives in the support layer around Coccinelle rather than in the matching engine itself, so its value comes from orchestration, probing, wrapping, or reporting.

## Important APIs/Data Structures
- External tool surface includes `basename`.

## Control Flow
- Execution is primarily top-down: parse arguments or environment, invoke external tools, and emit generated files or status output.
- The script iterates over file collections or probe candidates, which is where most of the work fan-out happens.

## Dependencies
- Hard dependencies visible in the body include `basename`.
- The script assumes a repository layout and current working directory that match its comments or embedded relative paths.

## Integration Points
- Bridges `tests/pycocci/patches/*.cocci` to matching code samples by basename and delegates execution to `./tools/pycocci --clean-proof`.
- Acts as a batch smoke-test entry point for Python-backed semantic patch support.

## Risks
- The control path fails fast on missing tools or unexpected formats, which is helpful for operators but can make partial-progress debugging harder.
- Behavior is tightly coupled to external tool output formats; version drift in those commands can break parsing or detection heuristics.

## Test/Build Signals
- File name `pycocci-check.sh` and location `sources/coccinelle/scripts` mark it as support infrastructure rather than engine core logic.
- Visible tool references: `basename`.
