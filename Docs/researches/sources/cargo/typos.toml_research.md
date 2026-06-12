# Research: sources/cargo/typos.toml

## Purpose
This file configures the `typos` spell-checking tool for Cargo so CI can catch real spelling mistakes without being overwhelmed by known false positives from hashes, short identifiers, third-party fixtures, or intentionally misspelled test data.

## Important APIs/Data Structures
- `[files]` defines `extend-exclude` patterns for directories and files that should not be scanned.
- `[default]` contains regex-based ignore lists for secrets, short words, hashes, and similar noisy tokens.
- `[default.extend-identifiers]` and `[default.extend-words]` whitelist specific identifiers or words that would otherwise be flagged.
- Custom typed sections like `[type.cargo_command]` and `[type.random-sample]` add per-glob allowances for targeted files.

## Control Flow
- The `typos` CLI loads this config, first excluding entire paths, then applying default regex ignores, then applying explicit identifier/word allowlists, and finally applying type-specific rules to matching globs.
- The structure is intentionally layered so broad noise is filtered first and narrowly scoped exceptions are reserved for remaining problematic files.

## Dependencies
- Depends on the external `typos` tool's TOML schema.
- Integrates with Cargo's CI or local lint workflows rather than with Cargo runtime code.

## Integration Points
- The file is referenced by spelling checks, so changes here directly alter CI signal quality.
- It documents repository-specific false positives such as `ERROR_FILENAME_EXCED_RANGE`, `Wwarnings`, `flate2`, and synthetic typo fixtures like `biuld`.

## Risks
- Over-broad regex ignores can hide genuine spelling issues; under-broad ignores will create recurring noisy CI failures.
- Type-specific exceptions are easy to forget when adding new typo-fixture files or changing filenames.

## Test/Build Signals
- The primary signal is whether `typos -c ...` passes in CI without masking real regressions.
- The presence of explicit comments explaining some allowances is a useful maintenance signal that exceptions are intentional, not accidental drift.
