# Research: sources/coccinelle/demos/macro_fix_standard.h

## Purpose
A helper macro file meant to be supplied with `-macro_file` when parsing `macro_parsing_problem.c`. It patches parser assumptions by defining a problematic `MALLOC` macro explicitly.

## Important APIs/Data Structures
- Concrete call/definition surface includes `MALLOC`, `malloc`.
- Preprocessor symbols defined locally include `MALLOC`.

## Control Flow
The file has no runtime control flow. It contributes one preprocessor definition and surrounding usage comments.

## Dependencies
- Its intended consumer is `spatch -macro_file demos/macro_fix_standard.h -parse_c demos/macro_parsing_problem.c`, so the header only matters in that parsing workflow.
- The sample assumes surrounding declarations or stubs for external symbols such as `MALLOC`, `malloc`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
