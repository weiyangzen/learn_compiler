# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/fence-indented.rs

## Purpose
This fixture ensures that frontmatter fences must start at the file margin. Leading whitespace before opening or closing delimiters is invalid.

## Important APIs/Data Structures
- Indented opening and closing lines.
- Expected rustc errors for invalid preceding whitespace and unclosed frontmatter.

## Control Flow
Because the fence is indented, rustc should not recognize it as valid frontmatter syntax. The file then falls back to ordinary parsing and emits the expected diagnostics.

## Dependencies
- Exercised by the generated test harness.

## Integration Points
- Documents the boundary between real frontmatter and “looks similar but is just Rust source,” which Cargo should defer to rustc for.

## Risks
- Parser changes around whitespace tolerance would affect whether Cargo or rustc owns the diagnostic path.

## Test/Build Signals
- Cargo-side harness treats this as a success case because `read-manifest` should defer to rustc-style output recorded in the paired `.stdout`.
- Comments explicitly note the defer-to-rustc intent.
