# Research: sources/gcc/gcc/m2/mc-boot/GmcPretty.h

## Purpose
`GmcPretty.h` defines the opaque pretty-printer interface used by mc emitters. It exposes callback types for character and newline output plus the stateful formatting operations implemented in `GmcPretty.cc`.

## Important APIs/Data Structures
- Opaque handle: `mcPretty_pretty`.
- Callback wrappers: `mcPretty_writeProc` and `mcPretty_writeLnProc`.
- State-management APIs: `initPretty`, `dupPretty`, `killPretty`, `pushPretty`, and `popPretty`.
- Formatting APIs: `setindent`, `setNeedSpace`, `noSpace`, `print`, `prints`, and `raw`.
- Position queries: `getindent`, `getcurpos`, `getseekpos`, `getcurline`.

## Control Flow
The header itself only declares the contract. Callers create a pretty context with write callbacks, use the formatting helpers while generating output, and may temporarily fork state with push/pop.

## Dependencies
It includes `GDynamicStrings.h` and the standard generated support headers. The opaque design keeps allocator and internal state details in the `.cc` file.

## Integration Points
This header is the bridge between generic formatting logic and concrete output backends such as file writers or stream assemblers. Any generator needing whitespace-aware emission can adopt the API without depending on `FIO_File`.

## Risks
The callback signatures are minimal, so error handling and destination ownership remain outside the interface. Since the handle is opaque, consumers must rely on implementation behavior for stack semantics and newline interpretation.

## Test/Build Signals
The declarations line up with the generated C ABI style used across mc-boot. Validation comes from successful linkage and from formatter-driven output tests in code-generation paths.
