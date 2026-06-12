# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/escape-hyphens-nonleading-2.rs

## Purpose
This regression fixture confirms that a non-leading `---` sequence adjacent to Unicode content is still accepted inside frontmatter text.

## Important APIs/Data Structures
- TOML description line `x ---🚧️`.
- Comment references regression `#141483`.

## Control Flow
The parser reads the frontmatter as a single block and should never treat the `---` substring as a close fence because a non-whitespace character precedes it.

## Dependencies
- Read by `script/rustc.rs`.
- Uses nightly frontmatter support.

## Integration Points
- Protects a specific parsing regression involving mixed ASCII and Unicode content near potential fence markers.

## Risks
- Subtle scanner changes around Unicode boundaries or dash detection could reintroduce the original bug.

## Test/Build Signals
- Marked `//@check-pass`.
- Manifest-read success is asserted by the generated harness.
