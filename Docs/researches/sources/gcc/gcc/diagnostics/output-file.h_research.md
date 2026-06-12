# Research: sources/gcc/gcc/diagnostics/output-file.h

## Purpose
`output-file.h` provides a small RAII wrapper around `FILE*` for diagnostics outputs. It tracks whether the stream is owned, preserves the underlying filename, and supports move-only transfer semantics.

## Important APIs/Data Structures
- `diagnostics::output_file` stores `FILE *m_outf`, `bool m_owned`, and `label_text m_filename`.
- The destructor closes the stream only when `m_owned` is true.
- Copy operations are deleted; move construction and move assignment transfer ownership and null out the source.
- `operator bool`, `get_open_file`, and `get_filename` expose the stored state.
- `try_to_open` is a static helper declared for implementation elsewhere.

## Control Flow
Callers either default-construct an empty wrapper or create one around an already opened stream/filename pair. Moving the wrapper transfers responsibility for closing the file. Destruction or move assignment closes any currently owned stream before replacing it.

## Dependencies
The header depends on `label-text.h` and on forward visibility of `context` and `line_maps` for the `try_to_open` declaration.

## Integration Points
This wrapper is used by logging, HTML output, SARIF/text output selection, and any sink factory that needs to return a file handle with clear ownership semantics.

## Risks
- A non-owned wrapper can still reference a dead `FILE*` if external lifetime is mishandled.
- The constructor asserts that filenames are non-null, making filename-less streams an unsupported use case in this abstraction.
- Destructor-based closing means misuse after move or destruction can become subtle.

## Test/Build Signals
There are no local tests here. Runtime correctness is implied by successful sink creation/destruction paths and by absence of leaked or double-closed diagnostic output streams.
