# Research: sources/bpf-next/drivers/soc/fsl/qbman/dpaa_sys.h

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/dpaa_sys.h`
- Purpose: shared DPAA utility header covering cache maintenance helpers, portal constants, assertions, ring math, reserved-memory API, and IRQ affinity helper.
- Important symbols: `DPAA_PORTAL_CE/CI`, `dpaa_flush/invalidate/touch_ro`, `DPAA_ASSERT`, `dpaa_cyc_diff()`, `DPAA_GENALLOC_OFF`, `QBMAN_MEMREMAP_ATTR`, `dpaa_set_portal_irq_affinity()`.
- Dependencies/integration: foundational header for BMan/QMan portal code and reserved-memory setup.
- Risks: cache helper semantics depend on architecture (`CONFIG_PPC` vs others); `dpaa_set_portal_irq_affinity()` silently picks any online CPU if requested CPU is invalid/offline.
- Study notes: this header encodes the CE-vs-CI portal mapping model shared across the DPAA1 code.
