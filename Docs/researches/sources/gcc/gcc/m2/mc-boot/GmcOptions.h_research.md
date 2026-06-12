# Research: sources/gcc/gcc/m2/mc-boot/GmcOptions.h

## Purpose
`GmcOptions.h` declares the public option-management surface for mc. It gives the rest of the compiler one place to parse CLI state, query feature toggles, access output configuration, and emit generated-file license headers.

## Important APIs/Data Structures
- `mcOptions_handleOptions` is the main parser entry point and returns the source file argument.
- Getter APIs expose flags and strings such as quiet/verbose, CPP command line, output file, H-file prefix, ignore-FQ, scaffold switches, and C real-type names.
- `mcOptions_writeGPLheader`, `mcOptions_setDebugTopological`, and `mcOptions_setSuppressNoReturn` expose controlled mutations after startup.
- The header uses `DynamicStrings_String` and `FIO_File`.

## Control Flow
This header contains declarations only. Typical control flow is: initialize runtime, call `mcOptions_handleOptions`, then consult getters throughout preprocessing, search, and code generation.

## Dependencies
It includes `GDynamicStrings.h` and `GFIO.h` in addition to the standard generated headers and boolean support.

## Integration Points
Many other mc-boot modules depend on this contract directly: `GmcPreprocess` uses the CPP string and verbosity flags, `GmcQuiet` gates printing on `getQuiet`, and emitters rely on the type and header-generation APIs.

## Risks
The API is intentionally global rather than instance-based, so it encodes a single active compiler configuration. Header consumers must also understand ownership loosely: returned `DynamicStrings_String` values are shared process state, not clearly documented fresh allocations.

## Test/Build Signals
The header follows the standard generated `EXTERN` pattern and should link against `GmcOptions.cc`. There are no inline checks here; build and runtime signals come from successful option parsing and downstream use of the getters.
