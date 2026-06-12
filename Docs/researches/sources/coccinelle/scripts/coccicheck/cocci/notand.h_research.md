# Research: sources/coccinelle/scripts/coccicheck/cocci/notand.h

## Purpose
Supplies a large built-in macro file for the C parser, defining or neutralizing macros that would otherwise obstruct parsing or create ambiguous control-flow representations.

## Important APIs/Data Structures
This is a C header full of `#define` directives. It includes parser “hint” macros such as `MACROSTATEMENT`-style placeholders, generic compatibility defines, kernel- and project-style attribute macros, and many stubbed control-flow-like macros normalized to parseable forms.

## Control Flow
There is no runtime control flow in the header itself. Its effect is preprocessor-level: when included as a builtins macro file, it shapes how source code is tokenized and parsed by replacing problematic macros with simplified expansions.

## Dependencies
Its comments note explicit cooperation with parser logic in `parsing_hack.ml`, which recognizes special magic strings emitted by some macro bodies.

## Integration Points
Used with the parser’s `-macro_file_builtins` option in `coccicheck` and related parsing workflows. It is an integration layer between real-world C macro ecosystems and the parser’s expectations.

## Risks
The file is large, heuristic, and environment-specific. Incorrect or stale macro definitions can change parse trees silently, mask real macro semantics, or conflict with project-local macro usage.

## Test/Build Signals
The best signal is improved parse coverage on representative codebases without introducing semantic misparses. Compilation of the header is not relevant; parser regression tests are.
