# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/escape-hyphens-nonleading-3.rs

## Purpose
This fixture validates that hyphens embedded after any non-whitespace character within frontmatter content do not terminate the block.

## Important APIs/Data Structures
- Description line `x ---y`.
- Standard `---` opening and closing fence.

## Control Flow
The frontmatter parser should scan until the real closing fence and preserve the internal dash run as plain string content. The trailing `main` is only there to keep the file syntactically complete.

## Dependencies
- Used by the generated frontmatter tests in `script/rustc.rs`.

## Integration Points
- Complements the other non-leading hyphen fixtures by covering a pure ASCII, single-line case.

## Risks
- Overly permissive fence matching based only on dash count could mis-handle inline content.

## Test/Build Signals
- `//@check-pass`.
- Paired `.stdout` expectation records successful manifest extraction.
