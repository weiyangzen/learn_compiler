# Research: sources/cargo/crates/mdman/src/main.rs

## Purpose
Implements the `mdman` CLI: parses arguments, validates output configuration, converts one or more input files, and reports chained errors to stderr.

## Important APIs/data structures
- Private `Options` struct with `format`, `output_dir`, `sources`, `url`, and `man_map`.
- Functions: `main`, `run`, `process_args`.

## Control flow
- `main` calls `run`, prints the top-level error and each cause in a readable nested format, then exits with code 1 on failure.
- `run`:
  - parses CLI args,
  - creates the output directory if missing,
  - for each source extracts the man section,
  - derives the output filename from the source basename and selected format extension,
  - rejects in-place overwrites via `same_file`,
  - calls `mdman::convert`,
  - writes the rendered output to disk.
- `process_args` performs manual argv parsing for:
  - `-t man|md|txt`
  - `-o <dir>`
  - `--url <base-url-ending-in-/>`
  - `--man name:section=link`
  - remaining positional source paths

## Dependencies
- Internal library crate `mdman::{Format, ManMap, extract_section, convert}`.
- External: `anyhow`, `same-file`, `url`.
- Std: `HashMap`, filesystem/path APIs.

## Integration points
- Wraps the library crate for workspace tooling or docs-generation scripts.
- `--man` entries populate `ManMap` consumed by the markdown formatter.

## Risks
- Argument parsing is hand-rolled and order-sensitive.
- `--url` requires a trailing slash and errors otherwise.
- Output file naming is based solely on the source basename, so duplicate basenames across directories can collide.

## Test/build signals
- No direct tests in this file.
- End-to-end test coverage of `mdman::convert` and `extract_section` reduces CLI risk, but argument parsing itself is largely untested here.
