# Research: sources/gcc/gcc/m2/mc-boot/GmcDebug.h

## Purpose

`GmcDebug.h` declares the bootstrap compiler's minimal debugging interface: one assertion helper and one conditional debug-print function.

## Important APIs/data structures

- `mcDebug_assert(bool q)`
  - Fatal invariant checker.
- `mcDebug_writeDebug(const char *a_, unsigned int _a_high)`
  - Writes a string only when debugging mode is enabled.

There are no exported data structures beyond the generated `PROC` compatibility typedefs.

## Control flow

Callers either:

1. Assert an invariant that must hold during compilation, or
2. Emit a temporary/internal debug message that may or may not be printed depending on options.

## Dependencies

- Only standard generated support headers and `bool` at the declaration level.
- The implementation adds the real dependencies on options, diagnostics, and output streams.

## Integration points

- Included by runtime/compiler helpers that want a lightweight assert primitive without depending directly on the full diagnostics subsystem.
- The implementation routes failures through `mcError`, so this header bridges low-level helpers to fatal compiler diagnostics.

## Risks

- The interface is intentionally sparse and global; there is no notion of debug category, severity, or context.
- The open-array string signature is generator-friendly but awkward for handwritten C++ callers.

## Test/build signals

- Compile-time compatibility with C and C++ consumers is covered by the usual `extern "C"` wrapper.
- Runtime behavior is only meaningful when exercised through assertion failures or internal-debugging mode.
