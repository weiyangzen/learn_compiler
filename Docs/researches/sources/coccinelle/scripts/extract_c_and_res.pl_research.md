# Research: sources/coccinelle/scripts/extract_c_and_res.pl

## Purpose
- This file is a git-based extractor that materializes old/new source snapshots and result scaffolding around a commit range.
- It lives in the support layer around Coccinelle rather than in the matching engine itself, so its value comes from orchestration, probing, wrapping, or reporting.

## Important APIs/Data Structures
- Named entry points include `pr2, mylog`.
- External tool surface includes `git, grep, find, mkdir, basename, dirname`.

## Control Flow
- Execution is organized around helper routines such as `pr2, mylog` plus a top-level argument/environment setup block.
- The script iterates over file collections or probe candidates, which is where most of the work fan-out happens.

## Dependencies
- Hard dependencies visible in the body include `git, grep, find, mkdir, basename, dirname`.
- Embedded file/path references include `copyright.txt, //coccinelle.gitlabpages.in, include/linux/header.h, /.res, /.h.res, foo.cocci, /.h, s/.h, /.c, f.res`.
- The script assumes a repository layout and current working directory that match its comments or embedded relative paths.

## Integration Points
- This file integrates as a git-based extractor that materializes old/new source snapshots and result scaffolding around a commit range, feeding either test orchestration, configure/bootstrap logic, or result summarization within the Coccinelle subtree.
- Its explicit path references show the neighboring scripts, test trees, or generated artifacts it expects to cooperate with.

## Risks
- Use of hard-coded temporary locations can create collisions, stale artifacts, or permission surprises across repeated runs.
- The control path fails fast on missing tools or unexpected formats, which is helpful for operators but can make partial-progress debugging harder.
- Behavior is tightly coupled to external tool output formats; version drift in those commands can break parsing or detection heuristics.

## Test/Build Signals
- File name `extract_c_and_res.pl` and location `sources/coccinelle/scripts` mark it as support infrastructure rather than engine core logic.
- Visible tool references: `git, grep, find, mkdir, basename, dirname`.
- Contains 2 named helper routine(s), indicating a nontrivial control surface.
