# Research: sources/gcc/gcc/genmddump.cc

## Purpose
`genmddump.cc` is a diagnostic/introspection generator that reads a machine description and prints a normalized dump after iterator expansion and `define_subst` transformation. The result is described in the file header as `tmp-mddump.md`, effectively giving GCC a post-expansion view of md content.

## Important APIs/data structures
The file uses GCC’s rtl/md reader interfaces rather than defining its own model. The key transient structure is `md_rtx_info info`, filled by `read_md_rtx(&info)` for each top-level md form.

The main helper APIs are:

- `init_rtx_reader_args(argc, argv)` to configure the md reader from CLI arguments.
- `read_md_rtx(&info)` to iterate through md records.
- `print_inline_rtx(stdout, info.def, 0)` to serialize the expanded rtl/md form.

Location metadata comes from `info.loc.filename` and `info.loc.lineno`, which are printed ahead of each dumped form.

## Control flow
`main` sets `progname`, initializes the md reader from arguments, and exits fatally if setup fails. It then enters a linear read loop:

1. Call `read_md_rtx(&info)`.
2. Print a source-location comment line for the record.
3. Print the transformed rtl/md node with `print_inline_rtx`.
4. Add a blank line separator.

Once the stream is exhausted, it flushes `stdout` and returns success unless the stream reports an error.

There is no filtering by rtx code and no secondary indexing or transformation in this file; all substantive normalization is delegated to the shared md reader/gensupport layer.

## Dependencies
The generator depends on GCC rtl infrastructure headers such as `rtl.h`, `tm.h`, `read-md.h`, and `gensupport.h`. Those provide both parsing and printing behavior.

Compared with other md generators, this file is intentionally thin. It does not own expansion algorithms, substitution logic, or output schema beyond simple framing text around each record.

## Integration points
Its integration point is the md-reader pipeline that already knows how to expand iterators and apply substitutions. This file is therefore best understood as a reporting frontend for shared md processing state.

The dumped stream can be consumed by developers, debugging scripts, or build diagnostics that need to inspect the effective md after preprocessing-like transformations.

## Risks
Because the file delegates almost all behavior, its correctness is tightly coupled to `read_md_rtx` and `print_inline_rtx`. Any changes in shared expansion or printing logic will change this tool’s output without changes here.

Output volume can be large for complex md files because the tool prints every transformed record in full. That makes it useful for debugging but potentially expensive in verbose build scenarios.

The header comment says program output uses `STDERR`, but the implementation writes to `stdout`. That comment/code mismatch is a maintenance risk for callers that trust the comment more than the implementation.

## Test/build signals
The primary success signal is a stream of repeated blocks:

- A comment line `;; <filename>: <lineno>`.
- The corresponding inline-printed md/rtl record.

Failures occur if reader initialization fails, md parsing aborts, or `stdout` cannot be flushed successfully. Output differences across builds are expected when shared md expansion behavior changes.
