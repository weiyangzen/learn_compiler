# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_hwdb.c

Source group: `group-001638-740f42d571b3`
Grouped report: `Docs/researches/groups/group-001638-740f42d571b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_hwdb.c`
Purpose: static hardware database for known GPU identities. It fills in full feature/spec fields when register-reported values are incomplete, inconsistent, or intentionally overridden for certain models/revisions.
Important symbols/config: `etnaviv_chip_identities[]` and `etnaviv_fill_identity_from_hwdb()`. Matching keys are `model`, `revision`, plus optionally `product_id`, `customer_id`, and `eco_id`, with `~0U` used as wildcard.
Integration role: `etnaviv_hw_identify()` in `etnaviv_gpu.c` consults this before trusting live feature/spec registers. Risks/study notes: copying the table then restoring original ID fields is deliberate so wildcard entries do not leak `~0U`; stale or incorrect entries would silently change feature exposure, clock-gating choices, and MMU/security behavior.
