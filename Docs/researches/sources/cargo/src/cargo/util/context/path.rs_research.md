# Research: sources/cargo/src/cargo/util/context/path.rs

## Purpose
This file provides config-specific wrappers for path-like values, especially paths that must resolve relative to where a config value was defined rather than relative to the current process.

## Important APIs/data structures
- `ConfigRelativePath(Value<String>)`: transparent wrapper preserving both raw string and `Definition`.
- Path resolution methods:
  - `resolve_path`
  - `resolve_templated_path`
  - `resolve_program`
- `PathAndArgs`: config representation of an executable plus argument list.
- `ResolveTemplateError` and `BracketType`: structured errors for invalid template placeholders/braces.

## Control flow
Relative path resolution uses `Value.definition.root(gctx.cwd())`, so file-defined values resolve relative to the config file's project root while env/CLI values resolve from cwd. Template resolution performs caller-supplied string substitutions, then rejects any leftover `{var}` patterns or unmatched braces before joining the result to the definition root. `PathAndArgs` deserializes from `Value<StringList>`, taking the first string as the executable and the rest as arguments; whitespace-split string fallback is also supported.

## Dependencies
It depends on `GlobalContext`, `Value`, `StringList`, `regex`, `serde`, and standard path types.

## Integration points
Schema structs use `ConfigRelativePath` for tool paths, HTTP CA files, target dirs, and other config paths. `TargetConfig` uses `PathAndArgs` for runners, and `GlobalContext::custom_build_dir` uses templated resolution.

## Risks
- Template validation is intentionally simple; any missed placeholder semantics would surface as bad path resolution later.
- `resolve_program` distinguishes names from paths by slash/backslash presence, so unusual platform-specific path spellings could be misclassified.

## Test/build signals
No direct tests live here. The API is narrow and relies on `Value` metadata and `GlobalContext` path-root semantics established elsewhere.
