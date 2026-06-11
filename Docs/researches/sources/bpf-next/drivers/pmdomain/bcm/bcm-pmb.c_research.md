# Research: sources/bpf-next/drivers/pmdomain/bcm/bcm-pmb.c

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/bcm/bcm-pmb.c`
Purpose: Broadcom PMB (Power Management Bus) genpd provider for selected BCMBCA SoCs. Important symbols: BPCM register/bit macros, controller/domain structs (`bcm_pmb`, `bcm_pmb_pm_domain`, `bcm_pmb_pd_data`), low-level serialized accessors `bcm_pmb_bpcm_read/write`, device-specific power helpers (`bcm_pmb_power_on_zone/device/sata`), and match tables for bcm4908/bcm63138. Dependencies: PMB bus access helpers `bpcm_rd/wr`, MMIO, OF match data, and generic PM domains. Integration role: wraps each supported PMB-controlled hardware block as a genpd, translating power on/off into BPCM zone control writes, then publishes a onecell provider. Risks: only a few device IDs are supported; unsupported IDs error at runtime from the generic callbacks; power-on paths do minimal status verification beyond register writes. Study notes: SATA has a special sequence beyond normal zone power-on, which is the main exception path to remember.
