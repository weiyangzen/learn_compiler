# Research: sources/bison/data/skeletons/traceon.m4

## Purpose
`traceon.m4` is a tiny debugging aid for m4 itself. It enables global GNU m4 tracing so skeleton expansion activity becomes visible during generator debugging.

## Important APIs/Data Structures
- `m4_debugmode(V)` enables verbose tracing mode.
- `m4_traceon()` turns on tracing for macro expansion.
- There are no parser runtime data structures in this file; it only affects generator-time behavior.

## Control Flow
- The file executes immediately when included.
- It first enables a tracing debug mode and then enables tracing itself.
- After inclusion, subsequent macro expansions in the current m4 process become trace-visible until tracing is disabled elsewhere.

## Dependencies
- Depends only on GNU m4's built-in tracing facilities.
- The comment notes that GNU m4 treats `-dV` in a position-independent way, which explains why the file forces equivalent behavior from within the script.

## Integration Points
- Used when developers need to debug skeleton expansion order or macro substitutions in the Bison generation pipeline.
- Because it has only side effects, it integrates by being included rather than by exporting named helper macros.

## Risks
- Inclusion is intentionally noisy. If enabled unintentionally, it can overwhelm logs and make automated output comparisons difficult.
- Since the effect is process-wide, it can expose macro expansions from unrelated included skeletons and complicate focused debugging.

## Test/Build Signals
- There is no runtime build signal beyond the presence of verbose m4 trace output.
- Practical validation is simply that macro-expansion traces appear when the file is included and disappear when it is not.
