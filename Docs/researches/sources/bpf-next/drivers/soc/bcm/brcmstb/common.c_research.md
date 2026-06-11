# Research: sources/bpf-next/drivers/soc/bcm/brcmstb/common.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/bcm/brcmstb/common.c`
- Purpose: exposes Broadcom STB `family_id` and `product_id`, then registers a generic Linux SoC device description.
- Important symbols: exported accessors `brcmstb_get_family_id()` and `brcmstb_get_product_id()`; `sun_top_ctrl_match[]` enumerates accepted top-control compatibles; `brcmstb_soc_device_early_init()` reads IDs very early, while `brcmstb_soc_device_init()` formats `family`, `soc_id`, and `revision`.
- Dependencies/integration: DT mapping via `of_find_matching_node`/`of_iomap`; `sys_soc` for `soc_device_register`; `arch_initcall` relies on the earlier `early_initcall` having populated the globals.
- Risks: IDs are process-global and immutable after early init; string formatting heuristics (`>> 16` vs `>> 8`) are encoded inline without comments beyond usage; allocation failure paths free strings manually.
- Study notes: this file is the source of `brcmstb_get_family_id()` used by `biuctrl.c`.
