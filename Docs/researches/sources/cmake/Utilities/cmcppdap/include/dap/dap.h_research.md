# Research: sources/cmake/Utilities/cmcppdap/include/dap/dap.h

## Purpose
This header declares explicit library initialization and termination hooks for cppdap.

## Important APIs/Data Structures
The only APIs are `dap::initialize()` and `dap::terminate()`. There are no data structures in this file.

## Control Flow
The documented lifecycle is reference-like but manual: users may rely on lazy static initialization by default, or call `initialize()` before using global cppdap objects and later pair it with `terminate()`. The comments explicitly say each `initialize()` must be matched by a `terminate()` and that calling `initialize()` after `terminate()` is undefined behavior.

## Dependencies
This file has no includes beyond its own include guard.

## Integration Points
Code embedding cppdap can use these functions to control library lifetime explicitly when cppdap objects appear in global state or other early/late initialization scenarios.

## Risks
The API is intentionally minimal and places lifecycle discipline on the caller. The undefined-behavior warning after `terminate()` means misuse can create shutdown-order bugs that will not be guarded here.

## Test/Build Signals
The file is purely an interface contract. The strong lifecycle comment is the main signal that initialization order has been problematic enough to warrant an explicit escape hatch.
