# Research: sources/gcc/contrib/texi2pod.pl

## Purpose

`texi2pod.pl` is a small Perl converter that extracts manpage-oriented content from Texinfo sources and emits Perl POD. The script is explicit about doing only “trivial” conversion: it does not attempt full Texinfo semantics, but instead recognizes a constrained subset used by GCC documentation to produce usable manual-page sections. It is oriented around `@c man begin ...` / `@c man end` markers and optional `-D` feature toggles that select which manpage blocks to keep.

## Important APIs and Data Structures

The script is written as one stateful top-level interpreter loop rather than as a set of classes. Its behavior is driven by a collection of global scalars, hashes, and stacks:

- `$output`: whether current lines should be accumulated into the current section.
- `$skipping`: whether a conditional or ignored Texinfo block is currently being skipped.
- `%sects`: accumulated POD content by manpage section name such as `NAME`, `DESCRIPTION`, or `SEEALSO`.
- `$section`: current section buffer before it is committed into `%sects`.
- `@endwstack`: nesting stack for open block types that must be closed by `@end`.
- `@skstack`: stack of previous skipping states for nested conditionals.
- `@icstack` and `$ic`: list-item marker state for `@itemize`, `@enumerate`, tables, and multitables.
- `@instack`, `$inf`, `$ibase`, and `@ipath`: include-file stack and include search path state.
- `%defs`: Texinfo variables and CLI `-D` toggles used by `@ifset`, `@ifclear`, `@value`, and manpage-title selection.
- `$fnno`: footnote numbering state.
- `$fn` and `$tl`: inferred output command/manpage name and title text.

The main helper subs are:

- `usage()`: hard-fails on unsupported CLI shape.
- `postprocess()`: the main inline Texinfo-to-POD transformer, including `@value`, formatting commands, references, URL/email handling, quote normalization, cross-reference removal, anchor stripping, and footnote extraction.
- `unmunge()`: restores escaped entities into final POD-safe text.
- `add_footnote()`: lazily creates a `FOOTNOTES` section and appends numbered items.
- `gensym()`: local Symbol-like helper that returns anonymous filehandle globs for nested include processing.

## Control Flow

Argument parsing happens first through a manual `while (shift)` loop. The script recognizes:

- `-Dflag` or `-D flag[=value]` to seed `%defs`,
- `-Ipath` or `-I path` to extend include search paths,
- optional input and output filenames.

It then opens the chosen input stream or falls back to `STDIN`, infers `$ibase` from the input path for relative includes, and optionally redirects `STDOUT` to the output file.

The main processing loop is `while (defined $inf) { while (<$inf>) { ... } ... }`, which naturally unwinds nested `@include` files by pushing the current filehandle on `@instack`, opening the included file into a fresh generated handle, then popping back when EOF is reached.

Within the line-processing loop, control proceeds in layered stages:

1. Discard certain Texinfo commands immediately, such as index commands, `@need`, `@group`, `@page`, `@node`, and `@ifnottex`.
2. Capture metadata lines like `@setfilename`, `@settitle`, and `@c man title ...`.
3. Enter or exit `@c man begin ...` / `@c man end` regions, using `%defs` to decide whether a named manpage block should be emitted.
4. Track `@set` and `@clear` variable definitions.
5. Ignore ordinary comments unless they are the special `@c man` directives already handled.
6. Process `@end ...` before general skipping logic so nested conditionals and block closures unwind correctly.
7. Update skip state for `@ifset`, `@ifclear`, `@ignore`, `@menu`, `@iftex`, and `@copying`.
8. If not skipping, perform entity normalization and special handling for verbatim-like blocks (`@example`, `@smallexample`, `@display`).
9. Handle single-line structural commands such as `@include`, section headings, and block starters for itemized/enumerated/table-like POD lists.
10. Rewrite `@item`, `@itemx`, `@headitem`, and multitable rows into POD `=item` entries.
11. Append the transformed line to `$section`, with tab indentation when inside verbatim-like blocks.

After all input files are exhausted, the script requires both a filename and title, synthesizes the `NAME` section as `"$fn - $tl"`, closes any pending `FOOTNOTES` list, and prints known manpage sections in a fixed order as POD `=head1` blocks after running each section body through `unmunge()`.

## Dependencies

This file depends only on core Perl features and built-in regex/string processing. There are no `use` statements; even `gensym()` is implemented inline instead of importing `Symbol`.

Its real dependency surface is format- and convention-based:

- Texinfo input that uses GCC’s `@c man begin ...` extraction markers
- Texinfo command subsets recognized by the script’s regexes
- optional `@include` file trees reachable from the current directory, the input-file base directory, or `-I` paths
- POD consumers such as Perl manpage tooling that accept the emitted `=head`, `=over`, and `=item` structure

## Integration Points

The converter bridges GCC Texinfo sources and manpage generation workflows:

- CLI `-D` toggles let callers choose document-specific blocks, for example selecting one named manpage out of a shared Texinfo source.
- `@set`/`@clear` and `@value{...}` allow the converter to respect Texinfo variable substitution enough for GCC docs conventions.
- `@include` processing lets the script follow split documentation trees without requiring an external preprocessor.
- The fixed output-section order normalizes diverse Texinfo input into traditional manpage layout: `NAME`, `SYNOPSIS`, `DESCRIPTION`, `OPTIONS`, `ENVIRONMENT`, `FILES`, `BUGS`, `NOTES`, `FOOTNOTES`, `SEE ALSO`, `AUTHOR`, `COPYRIGHT`.
- Footnotes are extracted into a dedicated POD section, preserving content that would otherwise be awkward in inline manpage text.

## Risks

The implementation is intentionally narrow and regex-heavy, which creates several limits and failure modes:

- It supports only a subset of Texinfo commands; unsupported constructs either pass through imperfectly or terminate the script when block nesting becomes inconsistent.
- Nesting discipline is strict. Mismatched `@end` commands or unknown block endings cause immediate `die`, which is appropriate for batch conversion but brittle for malformed inputs.
- Include recursion has no explicit cycle detection, so pathological include graphs can loop until resource exhaustion.
- Text rewriting is order-sensitive. The script relies on temporary entity munging (`&LT;`, `&GT;`, `&at;`, etc.) to protect later regex passes; adding new rules carelessly can corrupt markup.
- `postprocess()` only partially copes with nested POD markup and states that one level of un-nesting is sufficient “in practice,” so deeply nested Texinfo formatting may render incorrectly.
- Cross references and anchors are largely discarded rather than translated, which is acceptable for manpages but loses navigational information.
- The script insists on discovering both a filename and title; Texinfo inputs lacking those markers fail late after all parsing work.
- `add_footnote()` increments `$fnno` internally after `postprocess()` already increments it, so numbering and stored item labels depend on that two-stage mutation and are easy to misread during maintenance.

## Test/Build Signals

Several observable behaviors indicate whether the script is working correctly in a build pipeline:

- A successful run produces no output unless at least one `@c man begin ...` block is selected and both filename/title metadata are found.
- Missing includes, malformed CLI flags, mismatched block endings, or absent filename/title metadata all terminate the script via `die`, making failures obvious in automation.
- `-D` handling is central to selection logic: named `@c man begin SECTION NAME` blocks only emit when `%defs` contains `NAME`.
- Verbatim-like blocks should preserve indentation through tab prefixes and special-case handling for `@var`, `@samp`, and `@url`.
- Section ordering in the final POD is deterministic regardless of original Texinfo order because printing iterates over a hard-coded section list.
- The output is suitable for downstream POD/manpage tooling only if list constructs are balanced; the script explicitly emits `=over`/`=back` around itemized, enumerated, table, multitable, and footnote sections, so malformed output here is a strong signal of parsing drift.
