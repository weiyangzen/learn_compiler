# Research: sources/bpf-next/drivers/reset/reset-eyeq.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-eyeq.c`
Purpose: Multi-domain, type-driven reset controller for several Mobileye EyeQ OLB reset blocks, instantiated as auxiliary devices.

Important symbols/configuration: Reset IDs pack `(domain, offset)` using `FIELD_PREP`; `eqr_domain_descriptor` tables define domain type, valid bitmask, and base offset; domain types (`EQR_EYEQ5_SARCR`, `ACRP`, `PCIE`, `EYEQ6H_SARCR`) control register protocol and busy-wait timings. `eqr_of_xlate_onecell/twocells()` validate against per-domain masks.

Dependencies/integration: Auxiliary driver with reused OF nodes; base address arrives via `platform_data`; provider registration chooses 1-cell or 2-cell OF translation based on domain count.

Risks/study notes: This is one of the more complex reset drivers here: it has per-domain mutexes, different active-state conventions, long ACRP timeouts, and explicit valid-hole masking. `nr_resets` is computed as popcount of valid masks, but consumer-visible IDs are packed domain/offset values, not dense 0..N indices.
