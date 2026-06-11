# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_aca_v1_0.h

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_aca_v1_0.h`
Purpose: register-field decode macros and symbolic constants for ACA v1.0 parsing.

Important symbols/configuration:
- Bitfield extractors for ACA STATUS, IPID, MISC0, and SYND registers.
- Constants for notable extended error codes and specific SMN instance IDs used by bank matchers.
- Exports `ras_aca_func_v1_0`.

Dependencies:
- Includes `ras.h` and uses `GENMASK_ULL`.

Integration role:
- Hardware decode layer consumed by `ras_aca_v1_0.c`.

Risks:
- These macros are ABI-critical; wrong bit positions would silently poison all ACA interpretation.

Study notes:
- The file makes the parser readable by naming MCA/IPID fields explicitly.
