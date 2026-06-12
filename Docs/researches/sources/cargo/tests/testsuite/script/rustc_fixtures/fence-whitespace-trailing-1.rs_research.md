# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/fence-whitespace-trailing-1.rs

## Purpose
This fixture confirms that leading blank lines and trailing whitespace after opening and closing fences are accepted.

## Important APIs/Data Structures
- Blank lines before frontmatter.
- `---cargo` and `---` lines with trailing spaces/tabs.
- Tidy-ignore comments preserving whitespace.

## Control Flow
The parser should trim or tolerate allowed surrounding whitespace and still extract the frontmatter block successfully.

## Dependencies
- Exercised by `script/rustc.rs`.

## Integration Points
- Encodes whitespace normalization rules important for real-world script files edited on different platforms.

## Risks
- Editor cleanup or linter changes can accidentally erase the meaningful trailing whitespace.

## Test/Build Signals
- `//@ check-pass`.
- Success is snapshot-based through the paired stdout file.
