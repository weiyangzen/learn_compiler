# Research: sources/bpf-next/drivers/gpu/drm/radeon/uvd_v3_1.c

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/uvd_v3_1.c`
- Purpose: version-specific semaphore emission for UVD v3.1.
- Important symbols/configuration: same low/high address programming pattern as v2.2, but `UVD_SEMA_CMD` sets bit `0x80` in addition to wait/signal selection.
- Dependencies/integration: plugs into the same ring/semaphore abstraction as earlier UVD versions, using `nid.h` registers.
- Risks: behavior change is encoded as a literal command-bit difference; easy to miss if comparing only high-level call sites.
- Study notes: treat this as a protocol delta file rather than a full driver.
