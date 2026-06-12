# Research: sources/gcc/gcc/m2/mc-boot/GmcPreprocess.h

## Purpose
`GmcPreprocess.h` declares the single public preprocessing entry point used by the compiler front end to obtain a possibly preprocessed source file.

## Important APIs/Data Structures
- `mcPreprocess_preprocessModule(DynamicStrings_String filename)` returns either the original source path or the path to a generated temporary file.
- The interface uses `DynamicStrings_String` to stay consistent with the rest of mc-boot.

## Control Flow
There is no implementation here. Callers pass the selected source file path into `mcPreprocess_preprocessModule` before opening it for lexing.

## Dependencies
The header depends only on `GDynamicStrings.h` plus the shared generated support headers.

## Integration Points
This declaration is consumed by the main compilation pipeline. It is the only public surface needed from `GmcPreprocess.cc`, which keeps temp-file bookkeeping internal.

## Risks
The contract does not document ownership or lifetime in detail, so callers need out-of-band knowledge that returned temp files remain valid until process termination. There is also no explicit error channel beyond process exit in the implementation.

## Test/Build Signals
This header is minimal and generated. Build validation comes from linking against `GmcPreprocess.cc` and from end-to-end compiler runs that enable `--cpp`.
