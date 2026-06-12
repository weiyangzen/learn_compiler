# Research: sources/gcc/libdecnumber/dpd/decimal32Symbols.h

## Purpose
This header remaps decimal32 and shared DPD helper symbols for libgcc builds.

## Important APIs/Data Structures
There are no data structures. It renames the decimal32 API set, shared DPD conversion helpers, combination-field tables, and the shared `DPD2BIN`/`BIN2DPD` tables that are also used by decFloat-format code.

## Control Flow
Renaming is applied only when `IN_LIBGCC2` is defined. The file explicitly undefines the table names before reassigning them to private libgcc names.

## Dependencies
It depends on `IN_LIBGCC2` and is normally pulled in by `decimal32.h`.

## Integration Points
This header is part of the same symbol-isolation scheme as the decimal64/128 symbol headers, which matters because the shared DPD helpers are not decimal32-specific even though the header names are.

## Risks
The reuse of shared helper/table names means an incomplete or inconsistent rename policy can affect unrelated decimal formats. The dependency is not local to decimal32 alone.

## Test/Build Signals
The comment explaining dual use of `DPD2BIN` and `BIN2DPD` is the main design signal. Mixed-format libgcc linkage is the main real-world validation path.
