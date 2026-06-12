# Research: sources/gcc/gcc/m2/mc-boot/GTimeString.h

## Purpose
This header publishes the C ABI for the `TimeString` runtime unit. It gives callers access to a single procedure that writes a textual time representation into a caller-owned character buffer.

## Important APIs/Data Structures
The only public API is `TimeString_GetTimeString(char *a, unsigned int _a_high)`. No custom data structures are defined beyond the shared generated `PROC` boilerplate.

## Control Flow
The header is declaration-only. Its main control-flow implication is that callers provide the storage and length bound, so buffer sizing and any downstream use of the copied string are controlled externally.

## Dependencies
Only `config.h`, `system.h`, and `<stdbool.h>` are included. Unlike many neighboring headers, this one does not need `GSYSTEM.h` because the interface is just raw C types.

## Integration Points
The `extern "C"` wrapper allows the same header to be included from C or C++ code in the GCC runtime. It is the declaration partner to `GTimeString.cc`, and its simple buffer-oriented surface makes it usable from generated Modula-2 support code that cannot easily manage C++ strings.

## Risks
The header does not specify the minimum required buffer length or the exact output format, so callers must rely on implementation details or higher-level conventions. Because the API writes into mutable caller memory, null pointers or undersized buffers are the caller's responsibility.

## Test/Build Signals
The generated banner ties the file back to `TimeString.def`. Its very small surface area and lack of inline logic suggest testing should focus on the implementation and the wrapped time provider rather than the header itself.
