# Research: sources/binutils-gdb/etc/texi2pod.pl

Source group: `group-000170-3dd9ee4e9060`
Grouped report: `Docs/researches/groups/group-000170-3dd9ee4e9060_research.md`

## `sources/binutils-gdb/etc/texi2pod.pl`
Perl utility that converts a restricted subset of Texinfo into POD suitable for manpage generation. It is explicitly “trivial” conversion, but the script implements a real state machine for conditional blocks, include handling, section extraction, Texinfo inline markup, and footnotes.

Important symbols/configuration:
- Global state drives parsing: `%sects`, `$section`, `%defs`, `$output`, `$skipping`, `$shift`, stacks like `@endwstack`, `@skstack`, `@instack`, and footnote counter `$fnno`.
- CLI handling supports `-Dflag[=value]`, `-Ipath`, and ignores `--no-split` for makeinfo compatibility.
- `@c man begin SECTION [tag]` / `@c man end` delimit the content that is emitted, optionally gated by `-D` definitions.
- `postprocess` performs most Texinfo-to-POD transformation: `@value`, formatting commands, URL/reference handling, cross-reference stripping, anchor dropping, and footnote extraction.
- `unmunge` restores escaped entities into POD-safe forms.
- `gensym` provides anonymous filehandles for nested `@include`.

Dependencies/integration:
- Uses only core Perl-style features; no module imports are visible.
- Integrates with build rules that need manpage generation from `.texi`.
- Supports nested includes via `@include`, searching CWD, input base dir, then explicit `-I` paths.

Risks:
- The parser is intentionally partial; unsupported Texinfo constructs can die with explicit errors (`unknown command`, mismatched `@end`, missing title/filename).
- State is global and mutation-heavy, so nested block handling is fragile to extension.
- `add_footnote` increments `$fnno` internally while callers also increment after insertion, which makes numbering logic non-obvious and worth rechecking if modified.
- Regex-based formatting is shallow; comment says one nesting level “suffices” in practice, so deeply nested Texinfo markup may degrade.

Study notes:
- The core flow is: argument defs/includes -> selective section capture -> per-line normalization -> block-to-POD translation -> final ordered section emission.
- The emitted manpage order is fixed by the final `for $sect (...)` list, regardless of input order.
