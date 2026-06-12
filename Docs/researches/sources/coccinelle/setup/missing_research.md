# Research: sources/coccinelle/setup/missing

## Purpose
- This file is a automake compatibility wrapper for missing auxiliary tools.
- It lives in the support layer around Coccinelle rather than in the matching engine itself, so its value comes from orchestration, probing, wrapping, or reporting.

## Important APIs/Data Structures
- Named entry points include `program_details, give_advice`.
- External tool surface includes `make, sed`.

## Control Flow
- Execution is organized around helper routines such as `program_details, give_advice` plus a top-level argument/environment setup block.
- The script iterates over file collections or probe candidates, which is where most of the work fan-out happens.
- Option parsing gates behavior into multiple modes rather than one fixed action.

## Dependencies
- Hard dependencies visible in the body include `make, sed`.
- Embedded file/path references include `iro.umontreal.c, acconfig.h, Makefile.am, acinclude.m4`.
- As a `setup/` asset, it depends on autotools/configure conventions and is expected to run during bootstrap or dependency probing rather than normal semantic patch execution.

## Integration Points
- This file integrates as a automake compatibility wrapper for missing auxiliary tools, feeding either test orchestration, configure/bootstrap logic, or result summarization within the Coccinelle subtree.
- Its explicit path references show the neighboring scripts, test trees, or generated artifacts it expects to cooperate with.

## Risks
- Behavior is tightly coupled to external tool output formats; version drift in those commands can break parsing or detection heuristics.
- Bundled build helpers tend to age independently from the host autotools stack, so portability bugs can accumulate if they are not periodically refreshed.

## Test/Build Signals
- File name `missing` and location `sources/coccinelle/setup` mark it as support infrastructure rather than engine core logic.
- Visible tool references: `make, sed`.
- Contains 2 named helper routine(s), indicating a nontrivial control surface.
