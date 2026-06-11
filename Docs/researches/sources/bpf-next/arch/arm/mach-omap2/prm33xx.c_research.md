# Research: sources/bpf-next/arch/arm/mach-omap2/prm33xx.c

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm33xx.c`
- Purpose: AM33xx PRM backend: hardreset control, powerdomain state operations, warm/cold reboot selection, and suspend context save/restore for powerdomains.
- Important symbols: `am33xx_prm_{read,write,rmw}_reg()`, `am33xx_pwrdm_operations`, `am33xx_prm_global_sw_reset()`, and `am33xx_prm_ll_data`.
- Dependencies/integration: uses `prm_base`, `prm_reboot_mode`, `powerdomain` metadata, and common PRM registration. Reboot mode handling explicitly preserves historical warm-reset behavior except for `REBOOT_COLD`.
- Risks/study notes: several helpers return `-EINVAL` only when mask metadata is absent; actual register misuse otherwise goes unchecked. Context restore compares requested vs current powerstate before waiting, which is subtle but important.
