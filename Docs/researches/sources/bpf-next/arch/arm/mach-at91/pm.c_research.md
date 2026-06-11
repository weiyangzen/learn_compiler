# Research: sources/bpf-next/arch/arm/mach-at91/pm.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-at91/pm.c`
- Purpose and role: core AT91 suspend/standby/backup implementation. It owns global `soc_pm`, selects standby/suspend modes, maps DT-described PM/RAM controllers, configures wake sources/quirks, copies the SRAM suspend stub, and registers `platform_suspend_ops`.
- Key symbols/config: `struct at91_soc_pm`, `struct at91_pm_bu`, `at91_pm_begin/enter/end`, `at91_pm_modes_validate/init/select`, per-SoC init entrypoints (`sam9x60_pm_init`, `sama5d2_pm_init`, `sama7_pm_init`, etc.), DT match tables for PMC/RAMC/SHDWC/wakeup sources, and Ethernet WoL quirk handling via `at91_pm_config_quirks()`. Backup mode additionally stores resume metadata and DDR PHY calibration/scratch words in securam.
- Dependencies, risks, study notes: tightly coupled to DT compatibles, PMC/SHDWC/SFRBU register layouts, assembly stub offsets in `pm_suspend.S`, and secure monitor helpers in `sam_secure.*`. Risk areas are resource lifetime/reference handling around `of_find_device_by_node()`, mode fallback logic when required controllers are absent, very SoC-specific DDR/PHY backup restore assumptions, and wake-source correctness for ULP1/WoL edge cases.
