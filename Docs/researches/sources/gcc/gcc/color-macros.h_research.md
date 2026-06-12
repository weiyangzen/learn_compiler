# Research: sources/gcc/gcc/color-macros.h

## Purpose
`color-macros.h` defines GCC's reusable terminal color and formatting string macros for diagnostics and other console output. It packages ANSI SGR codes and related composition helpers into symbolic names so callers can build colored output sequences without embedding raw escape literals throughout the codebase.

## Important APIs/data structures
- Core composition macros:
  - `SGR_START` and `SGR_END` wrap ANSI control sequences;
  - `SGR_SEQ(str)` builds a full sequence from a payload string;
  - `SGR_RESET` emits the default reset sequence.
- Attribute/value constants include:
  - style tokens like `COLOR_BOLD`, `COLOR_UNDERSCORE`, `COLOR_BLINK`, and `COLOR_REVERSE`;
  - foreground colors `COLOR_FG_*` and `COLOR_FG_BRIGHT_*`;
  - background colors `COLOR_BG_*` and `COLOR_BG_BRIGHT_*`;
  - `COLOR_SEPARATOR` and `COLOR_NONE`.
- There are no structs or functions; the file is pure macro data.

## Control flow
- The header contains no runtime control flow. Its behavioral guidance is in comments: callers compose SGR payload fragments with separators and pass them through `SGR_SEQ(...)` or use `SGR_RESET`.
- The deliberate inclusion of `"\33[K"` in `SGR_END` means every completed SGR sequence also erases the rest of the line, addressing background-color and tab-behavior edge cases described in the file comments.

## Dependencies
- No code dependencies beyond a terminal that understands ANSI/SGR escape sequences.
- The comments explicitly note that GCC does not use `terminfo`/`ncurses`; these macros are a lightweight static compromise instead of capability-driven terminal handling.

## Integration points
- GCC diagnostic/color output code can include this header to keep color tokens standardized across the compiler.
- The macros are intentionally low-level, so higher-level formatting code is expected to choose when and how to combine them for warnings, errors, carets, or highlighted text.

## Risks
- `SGR_END` appends erase-to-end-of-line control characters, which is intentional for terminal correctness but can complicate log parsers or consumers expecting only raw color transitions.
- The design assumes SGR support and does not negotiate terminal capabilities; unusual terminals may ignore or mishandle these sequences.
- Because the file is macro-only, callers can still assemble invalid or conflicting sequences if they concatenate tokens incorrectly.

## Test/build signals
- This header is trivial to compile but meaningful behavior is only visible in terminal-output integration tests.
- Good validation signals are correctly reset colors, absence of lingering background color after wrapped lines, and sane behavior when diagnostic output is piped through pagers or log collectors.
- The extensive comment rationale is itself a maintenance signal: changes to `SGR_END` should be treated carefully because they encode hard-won terminal-behavior workarounds.
