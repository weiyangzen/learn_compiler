# Research: sources/coccinelle/scripts/stat_directory_complete.pl

## Purpose
- This file is a detailed per-directory statistics and metadata aggregation.
- It lives in the support layer around Coccinelle rather than in the matching engine itself, so its value comes from orchestration, probing, wrapping, or reporting.

## Important APIs/Data Structures
- Named entry points include `pr2, pr, mylog, plural`.
- External tool surface includes `spatch, git, make, grep, perl, wc, cat`.

## Control Flow
- Execution is organized around helper routines such as `pr2, pr, mylog, plural` plus a top-level argument/environment setup block.
- The script iterates over file collections or probe candidates, which is where most of the work fan-out happens.

## Dependencies
- Hard dependencies visible in the body include `spatch, git, make, grep, perl, wc, cat`.
- Embedded file/path references include `copyright.txt, //coccinelle.gitlabpages.in, base.c, base.res`.
- The script assumes a repository layout and current working directory that match its comments or embedded relative paths.

## Integration Points
- This file integrates as a detailed per-directory statistics and metadata aggregation, feeding either test orchestration, configure/bootstrap logic, or result summarization within the Coccinelle subtree.
- Its explicit path references show the neighboring scripts, test trees, or generated artifacts it expects to cooperate with.

## Risks
- The control path fails fast on missing tools or unexpected formats, which is helpful for operators but can make partial-progress debugging harder.
- Behavior is tightly coupled to external tool output formats; version drift in those commands can break parsing or detection heuristics.

## Test/Build Signals
- File name `stat_directory_complete.pl` and location `sources/coccinelle/scripts` mark it as support infrastructure rather than engine core logic.
- Visible tool references: `spatch, git, make, grep, perl, wc, cat`.
- Contains 4 named helper routine(s), indicating a nontrivial control surface.
