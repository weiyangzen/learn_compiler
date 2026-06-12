# Research: sources/coccinelle/changes.txt

## Purpose
This file is a human-maintained change log and roadmap for Coccinelle. It captures planned work, released features, language support changes, bug fixes, compatibility notes, and historical evolution across versions such as `1.1.0`, `1.0.9`, and older entries.

## Important APIs/Data Structures
- There are no executable APIs or code-level data structures.
- The effective structure is release-oriented plain text with headings such as:
  - `upcoming/planned/todo`
  - version sections (`1.1.0`, `1.0.9`, etc.)
  - category subsections (`Language`, `Features`, `Bugfix`)

## Control Flow
1. Maintainers append planned items in the roadmap section.
2. Released work is grouped under version headers and categorized for language changes, feature additions, and bug fixes.
3. Readers use the document as a narrative index of historical behavior and compatibility expectations rather than a machine-readable source.

## Dependencies
- No runtime dependencies.
- Organizationally depends on release discipline: the file is useful only if developers keep it synchronized with actual behavior.

## Integration Points
- Acts as project memory for maintainers trying to understand when a language feature, command-line option, or dependency change was introduced.
- Provides contextual signals for documentation, release notes, triage, and compatibility debugging.
- Mentions build/test expectations such as `make check-cpp`, Python support changes, and `Stdcompat.Stdlib` adoption, so it helps correlate source behavior with tooling history.

## Risks
- Because it is free-form text, it can drift from actual source behavior.
- The roadmap and historical entries mix future intentions with shipped facts, so automated consumers should not treat it as authoritative state.
- Missing exact dates and commit references makes forensic use weaker than a structured release database.

## Test/Build Signals
- Mentions recurring validation surfaces: C/C++ test commands, configure options, Python support, header handling, and portability work.
- Repeated references to parser, matching, and build changes signal that cross-version and cross-language compatibility are core project concerns.
