# Research: sources/gcc/libgcc/config/sh/linux-atomic.c

## Purpose
Exports SH Linux atomic built-in compatibility wrappers so older code that expects out-of-line `__sync_*` helper calls can still link against libgcc.

## Important APIs/Data Structures
- Key macros/constants: uint8_t_sz, uint16_t_sz, uint32_t_sz, typesz, concat, eval, genname, func1, genfuncs.
- Types/data structures: unsigned.
- Generated wrapper families: `genfuncs(...)` emits 8/16/32-bit wrappers for each `__sync_*` builtin.

## Control Flow
This file is mostly declarative: its control flow comes from the surrounding libgcc build or startup sequence that consumes these definitions.

## Dependencies
- Depends on backend-provided `__sync_*` builtins and a non-`NONE` SH atomic model to avoid generating self-recursive stubs.

## Integration Points
- Integrates as a target-specific piece of libgcc selected by the build configuration.

## Risks
- Generating these wrappers under the wrong SH atomic model would create infinite self-calls or no-op loops, as the file comment explicitly warns.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
