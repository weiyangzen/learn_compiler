# Research: sources/gcc/gcc/m2/mc-boot/GmcQuiet.h

## Purpose
`GmcQuiet.h` declares the quiet-aware printing wrappers used for optional status output.

## Important APIs/Data Structures
- `mcQuiet_qprintf0..4` mirror the `GmcPrintf` stdout APIs exactly, including explicit lengths and fixed arities.
- The header does not define additional state or types beyond the generated support macros.

## Control Flow
This is a declaration-only file. Callers invoke these wrappers when output should respect the global quiet flag.

## Dependencies
The header includes `GSYSTEM.h` and the common generated compatibility layer.

## Integration Points
It slots between status-reporting call sites and `GmcQuiet.cc`, which in turn defers to `GmcPrintf.cc`.

## Risks
Because the signatures mirror `GmcPrintf`, callers can easily mix the two APIs without a clear distinction between mandatory and suppressible output. The header also provides no hint that diagnostics should generally bypass quiet mode.

## Test/Build Signals
Build validation is limited to successful linkage with `GmcQuiet.cc`. Runtime validation comes from option-sensitive printing behavior.
