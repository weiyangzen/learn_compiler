# Research: sources/gcc/gcc/config/rs6000/darwin7.h

## Purpose
This header captures Darwin 7.x-specific quirks for the RS/6000 target, mainly around weak symbol handling and the minimum supported deployment version.

## Important APIs/Data Structures
- `TARGET_WEAK_NOT_IN_ARCHIVE_TOC` is forced to `1` because the toolchain generation did not export weak symbols from the archive TOC.
- `DEF_MIN_OSX_VERSION` is set to `"10.3.9"` as the default minimum deployment version.

## Control Flow
There is no local runtime logic. The macros are consumed by later driver and backend code that formats deployment-version defaults and weak-symbol handling.

## Dependencies
- The generic Darwin target layer that interprets `TARGET_WEAK_NOT_IN_ARCHIVE_TOC` and `DEF_MIN_OSX_VERSION`.

## Integration Points
This file is a version overlay used when configuring for Darwin 7.x systems, ensuring that driver defaults and weak-symbol assumptions match the older toolchain behavior.

## Risks
- Weak-symbol behavior is linker/toolchain-specific; using these settings on the wrong Darwin generation would cause archive lookup or symbol-resolution issues.
- The minimum deployment version influences library and CRT selection elsewhere, so stale defaults can break compatibility.

## Test/Build Signals
Signals are correct weak-symbol handling in archive scenarios and expected deployment-version defaults in driver output for Darwin 7.x configurations.
