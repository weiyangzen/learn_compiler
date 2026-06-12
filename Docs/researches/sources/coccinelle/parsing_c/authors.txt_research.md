# Research: sources/coccinelle/parsing_c/authors.txt
## Purpose
Records authorship metadata for the `parsing_c` component; in this subset it names Yoann Padioleau as the author.

## Important APIs/data structures
- The file is plain text and defines no programmatic API.
- Its effective data structure is a single-author attribution entry.

## Control flow
- No executable control flow.
- The file is consumed, if at all, as documentation or packaging metadata.

## Dependencies
- None at code level.
- Conceptually related to the adjacent `credits.txt` and `copyright.txt` metadata files.

## Integration points
- Can support release packaging, provenance tracking, or human-oriented repository documentation.
- Does not affect parser/runtime behavior directly.

## Risks
- Metadata can become stale if maintainership changes and the file is not updated.
- Single-name attribution may underrepresent later contributors.

## Test/build signals
- No build-time effect is visible from this file alone.
- Validation is documentary: presence, readability, and consistency with neighboring metadata files.
