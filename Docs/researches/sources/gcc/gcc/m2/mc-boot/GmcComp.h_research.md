# Research: sources/gcc/gcc/m2/mc-boot/GmcComp.h

## Purpose

`GmcComp.h` is the public entry-point header for the bootstrap `mc` compilation driver. It exposes the top-level compile operation and a pass-number query used by other parts of the frontend during a multi-pass compilation.

## Important APIs/data structures

- `void mcComp_compile(DynamicStrings_String s)`
  - Starts translation of one source file through the multi-pass `mc` pipeline.
- `unsigned int mcComp_getPassNo(void)`
  - Returns the active pass number or zero when no pass is running.

There are no custom structs beyond the usual generated `PROC_t`/`PROC` compatibility typedefs.

## Control flow

The interface implies a simple external lifecycle:

1. Caller prepares a source-path string.
2. Caller invokes `mcComp_compile`.
3. Internal code runs multiple parser/semantic passes.
4. Other modules may query `mcComp_getPassNo` while that pipeline is executing to specialize diagnostics or behavior by pass.

## Dependencies

- `GDynamicStrings.h`
  - The compile entry point consumes a `DynamicStrings_String`.
- Standard generated support headers and `bool`.

## Integration points

- Frontend driver code or command-line entry logic includes this header to launch compilation.
- Diagnostics or parser helpers that need pass-sensitive behavior can include it for `mcComp_getPassNo`.
- The implementation in `GmcComp.cc` binds this surface to the rest of the parser and AST pipeline.

## Risks

- The public API is intentionally narrow, so almost all state is implicit in global subsystems rather than explicit parameters.
- `mcComp_getPassNo` exposes mutable global process state; callers must not assume reentrancy or thread safety.

## Test/build signals

- Link-time success requires the companion implementation exporting both symbols.
- End-to-end frontend tests are the meaningful signal for `mcComp_compile`.
- Pass-sensitive diagnostics tests can validate that `mcComp_getPassNo` is coherent during compilation.
