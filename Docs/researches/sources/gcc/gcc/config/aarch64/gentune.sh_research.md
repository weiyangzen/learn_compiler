# Research: sources/gcc/gcc/config/aarch64/gentune.sh

## Purpose
Generates the `tune` machine attribute definition from the list of `AARCH64_CORE` entries in `aarch64-cores.def`.

## Important APIs/Data Structures
Uses a short AWK extraction over the input file to collect the third token of each `AARCH64_CORE` invocation and emits a `(define_attr "tune" ...)` form after light `sed` cleanup.

## Control Flow
The script prints a generated-file banner, runs AWK once to build a comma-separated core list, then prints the attribute definition lines and uses `sed` to trim the trailing comma before closing the RTL attribute expression.

## Dependencies
Depends on POSIX shell, AWK, `sed`, and the formatting of `aarch64-cores.def` entries.

## Integration Points
This is a generator utility for GCC machine description infrastructure. The produced `tune` attribute is consumed by scheduling/cost logic that keys off the selected AArch64 core.

## Risks
The extraction logic is simple and assumes the macro spelling and field positions in `aarch64-cores.def` remain stable. Formatting drift could corrupt the generated attribute list.

## Test/Build Signals
The main signal is successful regeneration and parsing of `aarch64-tune.md`. Secondary signals come from backend attribute-based code compiling and recognizing all expected tune names.
