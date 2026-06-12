# Research: sources/gcc/gcc/config/sh/newlib.h

## Purpose
This header is a tiny SH configuration overlay used when GCC is configured with `with_libgloss`. It adjusts the default library specification so SH bare-metal links pull in both newlib libc and libgloss support code.

## Important APIs/Data Structures
- `LIB_SPEC "-lc -lgloss"` is the only substantive override.
- No functions, structs, or target hooks are introduced.

## Control Flow
- Inclusion changes the driver’s default link line by appending `-lc -lgloss`.
- The behavior is unconditional once the header is part of the selected configuration.

## Dependencies
- Depends on a sysroot or build tree that actually provides `libc` and `libgloss`.
- Intended to layer onto an existing SH bare-metal configuration rather than stand alone.

## Integration Points
- Used by SH embedded targets that pair newlib with libgloss BSP support.
- Affects final link resolution for board support functions, startup glue, and low-level I/O shims normally provided by libgloss.

## Risks
- If `with_libgloss` is enabled but the expected library is missing, links fail late and somewhat opaquely.
- The forced order `-lc -lgloss` assumes the conventional dependency direction between the two libraries.

## Test/Build Signals
- The relevant build signal is successful bare-metal linking against newlib and libgloss.
- Regression tests should link a trivial program and verify unresolved BSP/runtime symbols are satisfied.
