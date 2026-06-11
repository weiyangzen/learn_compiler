# Research: sources/bpf-next/drivers/memory/brcmstb_memc.c

Source group: `group-002274-c2a4194b8879`
Grouped report: `Docs/researches/groups/group-002274-c2a4194b8879_research.md`

## `sources/bpf-next/drivers/memory/brcmstb_memc.c`
- Purpose: Broadcom STB DDR self-refresh power-down (SRPD) driver; exposes SRPD timeout and DDR clock frequency via sysfs and disables/re-enables SRPD across suspend/resume.
- Important symbols/config: `struct brcmstb_memc`, `brcmstb_memc_srpd_config()`, `brcmstb_memc_uses_lpddr45()`, per-hardware `srpd_offset` selected from `brcmstb_memc_of_match[]`; sysfs attrs are `frequency` (RO) and `srpd` (RW).
- Dependencies/integration: platform driver with DT `compatible` matching, MMIO via `devm_platform_ioremap_resource()`, `clock-frequency` DT property, simple PM ops.
- Risks/study notes: LPDDR4/5 writes are blocked because tuning is affected; `device_get_match_data()` is assumed non-NULL; `clock-frequency` read ignores failure and may leave `frequency` as 0; `CNTRLR_CONFIG_*_SHIFT` names are misleading because they are compared as field values, not used as shifts.
