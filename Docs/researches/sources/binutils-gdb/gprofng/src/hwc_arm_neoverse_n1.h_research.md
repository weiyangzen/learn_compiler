# Research: sources/binutils-gdb/gprofng/src/hwc_arm_neoverse_n1.h

Source group: `group-000475-77a9df8f4d1b`
Grouped report: `Docs/researches/groups/group-000475-77a9df8f4d1b_research.md`

## `sources/binutils-gdb/gprofng/src/hwc_arm_neoverse_n1.h`

Purpose: defines `arm_neoverse_n1_list[]`, a Neoverse N1 event catalog with a smaller, cleaner set of ARMv8 and N1-specific counters.

Important symbols/configuration:
- Uses the same simple raw-event macro pattern as other ARM headers.
- Organizes events by functional domain: bus, exception, general, caches, memory, retired, SPE, speculative operations, stall, TLB.
- Includes L3- and remote-access-oriented counters (`l3d_cache*`, `remote_access`) that are especially relevant on server-class N1 systems.

Dependencies/integration:
- Depends on shared `Hwcentry`/`INIT_HWC`/`STXT` definitions.
- Likely serves as a lower-maintenance server ARM profile compared with the very detailed Ampere table.

Risks:
- Several descriptions in the TLB section look copied from cache wording (`l2d_tlb_rd` described as `L2D cache access, read`), suggesting documentation mismatches.
- No “recommended” abstraction layer; users interact with raw names directly.
- Implementation-defined versus architectural boundaries are not marked beyond description text.

Study notes:
- This table is comparatively conservative: enough for cache/TLB/memory and SPE analysis, without deep front-end or scheduler internals.
- Useful contrast with `hwc_arm_ampere_1.h`: same platform family, much smaller implementation-defined surface.
