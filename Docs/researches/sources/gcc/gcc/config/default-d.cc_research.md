# Research: sources/gcc/gcc/config/default-d.cc

## Purpose
Instantiates the default D front-end target hook table for targets that do not provide a specialized D support file.

## Important APIs/Data Structures
- `struct gcc_targetdm targetdm = TARGETDM_INITIALIZER;` is the single exported object.
- The file comment records the layering rule that target-specific D hook definitions should live in `tm_d.h`.

## Control Flow
No runtime behavior exists; this file is purely a link-time definition of the default D hook table.

## Dependencies
- `tm_d.h`, `d/d-target.h`, and `d/d-target-def.h` provide the types and initializer macro.

## Integration Points
- Serves as the generic fallback when a target does not substitute its own `targetdm`.
- Contrasts with Darwin and DragonFly D files, which override the default hook object with OS-specific metadata hooks.

## Risks
- Minimal implementation means any missing target customization will fall back quietly to generic D behavior.
- Including `tm.h` is explicitly avoided to keep this generic object independent of architecture-heavy headers.

## Test/Build Signals
- Successful compilation and linkage are the primary signals.
- Runtime behavior is validated indirectly by D front-end target queries on platforms using the default hook table.
