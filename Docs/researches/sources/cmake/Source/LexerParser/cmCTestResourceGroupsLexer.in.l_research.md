# Research: sources/cmake/Source/LexerParser/cmCTestResourceGroupsLexer.in.l

## Purpose
This is the hand-authored Flex source that defines how CTest resource-group specifications are tokenized and translated into helper callbacks. Unlike the generated `.cxx` and `.h`, this file contains the real semantic intent: it recognizes process counts, resource identifiers, per-resource slot counts, delimiters, and end-of-input conditions for a compact resource-group grammar.

## Important APIs/Data Structures
- `%option prefix="cmCTestResourceGroups_yy"`: forces generated symbols into a dedicated namespace.
- `%option reentrant`, `%option noyywrap`, `%option nodefault`, `%pointer`: configure a reentrant scanner with explicit default-rule handling.
- Start conditions:
  - `RESOURCE_GROUPS_START`
  - `RESOURCE_GROUPS_END`
  - `RESOURCE_START`
  - `RESOURCE_COUNT`
  - `RESOURCE_END`
- Token patterns:
  - `NUMBER [0-9]+`
  - `IDENTIFIER [a-z_][a-z0-9_]*`
- Helper-facing APIs used through `yyextra`:
  - `SetResourceType(std::string(...))`
  - `SetProcessCount(std::stoll(...))`
  - `SetNeededSlots(std::stoll(...))`
  - `WriteRequirement()`
  - `WriteProcess()`

## Control Flow
The file describes a small state machine over a delimiter-driven input format.

- In `INITIAL`, `RESOURCE_GROUPS_START`, or `RESOURCE_START`, an `IDENTIFIER:` token moves the scanner into `RESOURCE_COUNT` and records the resource type with the trailing colon removed.
- In `INITIAL` or `RESOURCE_GROUPS_START`, a `NUMBER` is treated as a process count. The scanner moves to `RESOURCE_GROUPS_END` and stores that count.
- In `RESOURCE_COUNT`, a `NUMBER` is interpreted as the needed slot count for the current resource. The scanner moves to `RESOURCE_END`, stores the slot count, and immediately finalizes the requirement through `WriteRequirement`.
- In `RESOURCE_GROUPS_END` or `RESOURCE_END`, one or more commas move to `RESOURCE_START`, enabling additional resources within the same process group.
- In `INITIAL`, `RESOURCE_GROUPS_START`, or `RESOURCE_START`, one or more semicolons move to `RESOURCE_GROUPS_START`, effectively separating empty or upcoming process groups.
- In `RESOURCE_GROUPS_END` or `RESOURCE_END`, semicolons both reset to `RESOURCE_GROUPS_START` and call `WriteProcess`, finalizing the current process group.
- EOF in `RESOURCE_START`, `RESOURCE_GROUPS_END`, or `RESOURCE_END` also finalizes the current process via `WriteProcess` and returns success.
- EOF in `INITIAL` or `RESOURCE_GROUPS_START` returns success without emitting anything new.
- Any other EOF path or any unmatched character returns `1`, signaling malformed input.

The rule ordering matters because this grammar uses lexer states rather than a separate parser to determine whether a number is a process count or a resource slot count.

## Dependencies
- Includes `cmCTestResourceGroupsLexerHelper.h`, which provides the helper object stored in `yyextra`.
- Includes `<string>` and `<cstddef>`, and uses `std::string` plus `std::stoll`.
- Pulls in `<termios.h>` on non-Windows platforms, likely due to generated-lexer portability requirements rather than visible rule logic.
- Depends on Flex start-condition semantics and reentrant scanner support.

## Integration Points
- The main integration seam is `yyextra`: callers provide a helper object that receives all parsed results and performs any accumulation or emission logic.
- The generated scanner will be exposed through the companion header and implementation files, so this source indirectly defines the behavior of `cmCTestResourceGroups_yylex`.
- The file includes explicit regeneration instructions and post-processing steps, meaning build tooling or maintainers are expected to translate this source into the checked-in `.cxx` and `.h`.

## Risks
- Grammar validation is intentionally minimal. Any unknown character or invalid state/EOF combination returns a generic failure code with no rich diagnostic context here.
- The grammar is state-sensitive; small changes to delimiter handling can alter whether `WriteProcess` is called at separators or EOF.
- Numeric parsing uses `std::stoll` directly on matched text, so range and formatting failures can propagate as exceptions if not constrained elsewhere.
- Because business behavior is encoded in lexer actions rather than a distinct parser, maintenance requires careful reasoning about state transitions and side effects together.

## Test/Build Signals
- The file documents the exact Flex command needed to regenerate the scanner and header.
- It also documents required cleanup steps after generation: trimming whitespace, removing trailing blank lines, and inserting `#include "cmStandardLexer.h"` at the top of the generated `.cxx`.
- `%option nodefault` is a useful quality signal: unexpected input will not silently fall through to generic echo behavior.
- The EOF and invalid-character branches provide the primary correctness boundaries to target in tests: empty input, single process, multiple resources separated by commas, multiple processes separated by semicolons, trailing separators, and malformed tokens.
