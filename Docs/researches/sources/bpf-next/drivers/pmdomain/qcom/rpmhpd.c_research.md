# Research: sources/bpf-next/drivers/pmdomain/qcom/rpmhpd.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/qcom/rpmhpd.c`
Purpose: RPMh-backed Qualcomm power domain provider translating generic PM-domain on/off/performance-state requests into RPMh ARC corner votes. Important symbols: `struct rpmhpd`, `rpmhpd_aggregate_corner()`, `rpmhpd_send_corner()`, `rpmhpd_update_level_mapping()`, `rpmhpd_sync_state()`, and the many static SoC descriptor tables mapping power-domain IDs to reusable `rpmhpd` instances. Dependencies/integration: relies on Qualcomm command DB (`cmd_db_read_addr`, aux-data level mapping, slave ID checks), RPMh transport (`rpmh_write`, `rpmh_write_async`), DT bindings for domain IDs, and genpd onecell provider/subdomain relationships. Risks/study notes: state is stored in long-lived static domain objects reused across SoC descriptors, so probe ordering and single-instance assumptions matter; pre-sync behavior intentionally clamps votes to max level, and peer/active-only aggregation is the core concept to understand.
