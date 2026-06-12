# Research: sources/cargo/src/cargo/diagnostics/report.rs

## Purpose
`report.rs` provides small, reusable helpers for locating manifest paths and TOML spans so diagnostics can point at exact keys and values rather than only printing file paths.

## Important APIs/Data Structures
- `rel_cwd_manifest_path` renders a manifest path relative to the current working directory when possible.
- `get_key_value` walks a parsed `toml::Spanned<DeTable>` using a mixed key/index path and returns the spanned key and value.
- `get_key_value_span` converts that into a `TomlSpan { key, value }`.
- `TomlIndex<'i>` and the `AsIndex` trait let callers mix string keys and numeric array offsets in one path expression.

## Control Flow
`get_key_value` starts at the document root, resolves the first key, then iteratively descends through tables, arrays of values, or explicit array offsets. It handles the special case where a key step is used against an array by searching for a matching string element. Higher-level lint rules usually call `get_key_value_span`, then feed the resulting byte ranges into `Snippet` annotations or patches.

## Dependencies
This module depends on `pathdiff` for relative path rendering, `toml`'s deserializer-side `DeTable`/`DeValue` types for parsed manifests, and `GlobalContext` for the current working directory.

## Integration Points
Nearly every lint rule imports `get_key_value_span` and `rel_cwd_manifest_path`. The helper therefore sits on the hot path for span-accurate reports and fix-it patches across diagnostics.

## Risks
The traversal logic assumes Cargo's parsed TOML shape and contains branchy behavior for arrays and tables. If schema representation changes, span lookup can quietly return `None`, degrading diagnostics to path-only output. Because spans are byte ranges into original contents, mistakes here would produce misleading highlights or broken patches.

## Test/Build Signals
There are no local tests. The strongest signals are downstream lint tests that assert rendered annotations or fix suggestions, because those depend on these helpers returning the correct spans.
