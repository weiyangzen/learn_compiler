# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/fence-whitespace-trailing-2.rs

## Purpose
This fixture checks that a frontmatter infostring may start after leading whitespace on the opening fence line.

## Important APIs/Data Structures
- Opening line `--- \tcargo`.
- Standard closing `---`.

## Control Flow
The parser should accept the infostring after initial whitespace and continue manifest extraction normally.

## Dependencies
- Included in the generated rustc fixture harness.

## Integration Points
- Covers a narrower whitespace rule than the prior trailing-whitespace fixture: whitespace before the infostring token itself.

## Risks
- Token splitting around tabs/spaces can change infostring recognition.

## Test/Build Signals
- Successful `read-manifest` expected via paired stdout data.
