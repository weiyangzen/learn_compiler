# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_pathmatch.c

## Purpose
Implements libarchive's internal pathname glob matcher with support for `*`, `?`, bracket classes, backslash escaping, optional anchoring, and wide-character variants.

## Important APIs/data structures
- `__archive_pathmatch(const char *p, const char *s, int flags)` and `__archive_pathmatch_w(...)`: exported internal matchers.
- `pm` / `pm_w`: recursive core match engines.
- `pm_list` / `pm_list_w`: character-class evaluators for `[ ... ]` ranges and negation.
- `pm_slashskip` / `pm_slashskip_w`: normalize repeated `./` and `/` path segments.
- Flags from the companion header: `PATHMATCH_NO_ANCHOR_START` and `PATHMATCH_NO_ANCHOR_END`.

## Control flow
The public entry points optionally strip an initial `^` or terminal `$` meaning when the corresponding anchor-relaxing flags are set, then call the core matcher. The core matcher walks pattern and subject character by character. `*` collapses repeated stars and recurses against every remaining subject suffix, `?` consumes one character, bracket expressions delegate to `pm_list`, `/` triggers slash normalization, and backslashes remove special meaning from the next character. End-of-pattern handling is specialized so paths like `dir`, `dir/`, and `dir/.` can compare equal in anchored-end mode.

## Dependencies
- `archive_platform.h` for feature macros.
- Standard string/wchar support.
- Publicly paired private header `archive_pathmatch.h`.

## Integration points
This matcher is consumed directly by `archive_match.c` for include/exclude semantics. Because both narrow and wide variants are present, it also supports Windows-oriented path matching without duplicating algorithm logic elsewhere.

## Risks
Wildcard recursion can become expensive on adversarial patterns with many stars. The matcher intentionally deviates from shell globbing in path-normalization details and optional anchoring behavior, so callers must understand libarchive's semantics rather than assume POSIX `fnmatch`. Wide and narrow implementations need to stay behaviorally identical.

## Test/build signals
Tests should cover escaped metacharacters, bracket negation and ranges, `./` normalization, trailing slash equivalence, start/end anchoring flags, repeated `*`, malformed unterminated brackets, and parity between narrow and wide-character paths.

