# Research: sources/gcc/fixincludes/genfixes

## Purpose
`genfixes` is the shell entrypoint that regenerates `fixincl.x` from `inclhack.def` using AutoGen. It is part of the build-time generation pipeline, not the runtime fix-application path.

## Important APIs/Data Structures
- Shell variables:
  `AG` accumulates `autogen` arguments.
  `not_done` controls option parsing.
- Supported API surface:
  `-D <name>` and `-D<name>` to define AutoGen symbols when processing `inclhack.def`.
- Output artifact: `fixincl.x`.

## Control Flow
1. Parse optional `-D` defines and help flag `-?`.
2. Build the `autogen` command line.
3. Verify that `autogen -v` reports a version matching the expected `5.x` family.
4. On version failure, warn, `touch fixincl.x`, and exit nonzero.
5. On success, run `autogen ... inclhack.def` to regenerate the generated source.

## Dependencies
- Requires `/bin/sh`, `autogen`, `fgrep`, and write access in the current directory.
- Consumes `inclhack.def`.
- Produces the generated file that `fixincl.c` includes as `fixincl.x`.

## Integration Points
- Developer/build workflow uses this script whenever fix definitions in `inclhack.def` change.
- `fixincl.c` compile-time inclusion of `fixincl.x` makes this generator effectively a source dependency.
- The test fixtures under `tests/base/...` reflect generated fix behavior rooted in this script’s output.

## Risks
- The AutoGen version check is deliberately narrow; newer incompatible versions or missing installations stop regeneration.
- Touching `fixincl.x` on failure prevents complete build collapse but can leave stale generated content in place.
- Any drift between `inclhack.def` expectations and the installed AutoGen templates lands here.

## Test/Build Signals
- Primary build signal is successful regeneration of `fixincl.x`.
- Failure signal is the explicit “AutoGen appears to be out of date or not correctly installed” message.
- Downstream compile success of `fixincl.c` is the final confirmation that the generated file is structurally valid.
