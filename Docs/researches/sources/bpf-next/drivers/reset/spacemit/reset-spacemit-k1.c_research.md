# Research: sources/bpf-next/drivers/reset/spacemit/reset-spacemit-k1.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/spacemit/reset-spacemit-k1.c`
- Purpose: SpacemiT K1 reset tables and auxiliary-driver registration for multiple CCU subdomains (`mpmu`, `apbc`, `apmu`, `rcpu`, `rcpu2`, `apbc2`).
- Key symbols: large static `ccu_reset_data` arrays keyed by DT binding reset IDs; `K1_AUX_DEV_ID()` maps auxiliary device names like `"spacemit_ccu.k1-apmu-reset"` to the table pointer consumed by common probe.
- Dependencies/integration: depends on K1 syscon register-offset headers and the common exported `spacemit_reset_probe`.
- Risks/study notes: correctness is almost entirely in the tables; some resets use assert-only or deassert-only masks, so study hardware clock/reset register semantics before modifying entries.
