# Research: sources/cargo/src/cargo/core/compiler/fingerprint/dep_info.rs

## Purpose
This file manages Cargo's dep-info pipeline: parsing rustc's makefile-style `.d` output, translating it into Cargo's compact encoded format, restoring it later for fingerprint checks, and handling optional file checksums.

## Important APIs/data structures
- `RustcDepInfo`: in-memory dep-info with `files` and tracked environment variables.
- `DepInfoPathType`: distinguishes package-root-relative from build-root-relative stored paths.
- `EncodedDepInfo`: Cargo's serialized dep-info format with `parse` and `serialize`.
- `translate_dep_info`: converts rustc `.d` output into Cargo's internal on-disk format.
- `parse_rustc_dep_info`: parser for makefile-style rustc dep-info, including `# env-dep:` and `# checksum:` comments.
- `parse_dep_info`: loads Cargo's encoded dep-info back into `RustcDepInfo`.
- `ChecksumAlgo`, `Checksum`, and `InvalidChecksum`: checksum representation, parsing, formatting, and computation utilities.

## Control flow
`translate_dep_info` parses rustc's `.d` file, canonicalizes package/build roots, filters environment-variable dependencies, rewrites file paths into relative path records where possible, and writes an `EncodedDepInfo` blob. Its env filtering is intentionally selective: Cargo drops env vars synthesized for the invocation itself, except values that should remain tracked through manifest metadata, `[env]` config, or the `CARGO` path. Path serialization canonicalizes against `rustc_cwd`, prefers build-root-relative storage, optionally keeps package-relative paths depending on `allow_package`, and otherwise stores paths as build-root-relative records even when they are absolute.

`parse_rustc_dep_info` reads line-oriented rustc output, capturing the first dependency list after `: `, unescaping wrapped file names, parsing `# env-dep:` comments with custom newline/backslash unescaping, and associating optional checksums from `# checksum:` comments. `parse_dep_info` performs the reverse translation from Cargo's encoded binary format into absolute paths using `make_absolute_path`. The encoded format itself is versioned, guarded with a magic marker to deliberately fail old parsers, and supports optional checksum payloads per file. `Checksum::compute` streams file contents through either SHA-256 or Blake3 using a reusable buffer.

## Dependencies
- Process/config context: `ProcessBuilder`, `ManifestMetadata`, `CARGO_ENV`.
- Path and hashing utilities: `paths`, `Sha256`, `blake3`, `hex`.
- Standard I/O traits and `serde` support for checksum serialization.

## Integration points
- Cargo fingerprinting reads and writes this encoded dep-info as part of freshness checks.
- `build_runner/mod.rs` calls higher-level dep-info output logic after unit compilation; that logic depends on these translation/parsing routines.
- Build-script and env handling matter here because `translate_dep_info` explicitly removes invocation-synthesized env vars from rebuild tracking.

## Risks
- The format is intentionally custom and version-sensitive; parser/serializer drift would force unnecessary rebuilds or, worse, miss invalidation.
- The env filtering logic intentionally ignores some values like `OUT_DIR` relocations, and the file comments acknowledge edge cases where moved target directories may not trigger recompilation.
- Path canonicalization can fail when `--remap-path-prefix` rewrites dep-info paths to non-existent values, so the code falls back to less precise absolute paths.
- Rustc dep-info parsing is line- and comment-format dependent, making it sensitive to upstream output changes.

## Test/build signals
- This file includes an internal `#[cfg(test)]` module covering encoded-format round trips, checksum support, magic-marker behavior, and rejection of older v0 layouts.
- `CURRENT_ENCODED_DEP_INFO_VERSION` is an explicit build-cache compatibility signal.
- Warnings on parse failure in `parse_dep_info` show Cargo treats unreadable or corrupt dep-info as a rebuild trigger rather than a hard crash.
