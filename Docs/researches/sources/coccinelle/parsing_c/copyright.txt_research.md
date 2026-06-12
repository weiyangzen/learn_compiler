# Research: sources/coccinelle/parsing_c/copyright.txt
## Purpose
Provides license and provenance information for the `parsing_c` library, identifying copyright holders and stating GPLv2 distribution terms.

## Important APIs/data structures
- Plain-text legal metadata only; no code API.
- Data carried includes component name, named institutions/authors, and the licensing notice.

## Control flow
- No executable control flow.
- Consumption is documentary, packaging-related, or for repository compliance checks.

## Dependencies
- No code dependencies.
- Semantically paired with adjacent `authors.txt` and `credits.txt`.

## Integration points
- Supports redistribution/compliance workflows.
- May be referenced by broader project documentation or release tooling.

## Risks
- Legal metadata can diverge from actual repository licensing if not maintained.
- The text references `license.txt`, so missing or inconsistent top-level licensing documents would reduce clarity.

## Test/build signals
- No build-time effect.
- Validation is external: license audits, packaging review, and consistency checks across project metadata.
