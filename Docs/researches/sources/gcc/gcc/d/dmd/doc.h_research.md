# Research: sources/gcc/gcc/d/dmd/doc.h

## Purpose
This header publishes the C++ entry point for D documentation generation over a parsed module and an output buffer.

## Important APIs/data structures
- `dmd::gendocfile(Module *m, const char *ddoctext_ptr, d_size_t ddoctext_length, const char *datetime, ErrorSink *eSink, OutBuffer &outbuf)`

## Control flow
The header is declarative. Callers provide a module, raw DDoc text, a timestamp string, an error sink, and an output buffer; the implementation performs documentation generation and writes into `outbuf`.

## Dependencies
- `root/dcompat.h` for `d_size_t`
- Forward declarations: `Module`, `ErrorSink`
- Implicit dependency on `OutBuffer`

## Integration points
- Bridges C++ callers to the DMD documentation subsystem.
- Uses `OutBuffer` as the shared text output mechanism and `ErrorSink` for diagnostics.

## Risks
- The interface assumes the caller manages the lifetime and contents of both input text and output buffer correctly.
- Documentation generation is often recursion- and formatting-heavy, so downstream implementation issues may propagate large malformed outputs from a simple call surface.

## Test/build signals
- Signals come from successful DDoc generation and correctly populated `OutBuffer`.
- Regressions would show as malformed docs, missing output, or diagnostics routed incorrectly through the error sink.
