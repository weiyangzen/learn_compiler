# Research: sources/coccinelle/parsing_c/credits.txt
## Purpose
Captures human-oriented acknowledgments and conceptual lineage for the `parsing_c` subsystem, including heuristic parsing ideas and prior grammar/tool inspirations.

## Important APIs/data structures
- No executable API.
- Content is structured as brief prose plus a list of inspirations: Julia Lawall, Jeff Lee’s C grammar, and tools such as FrontC, CIL, and EDG.

## Control flow
- No executable control flow.
- Read only as metadata/documentation.

## Dependencies
- None in code.
- Semantically related to `authors.txt` and implementation comments that cite design motivations.

## Integration points
- Useful for maintainers tracing design heritage or academic/tooling influences.
- May inform documentation or attribution outside the code path.

## Risks
- Inspiration lists can age poorly and may omit later influences.
- The informal tone and question marks indicate this is historical context, not authoritative technical specification.

## Test/build signals
- No build impact.
- Verification is documentary consistency only.
