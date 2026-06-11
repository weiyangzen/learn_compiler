# Research: sources/bpf-next/arch/arm/mach-at91/pm_suspend.S

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-at91/pm_suspend.S`
- Purpose and role: suspend/resume routine executed from SRAM while DRAM and clocks are being reconfigured; handles standby, ULP0/ULP1, and backup transitions.
- Key symbols/config: `at91_pm_suspend_in_sram`, macros for self-refresh enable/disable, PLLA disable/restore, master clock switching, SAMA7-specific DDR PHY/UDDRC handling, and backup shutdown via SHDWC/SFRBU. It consumes `PM_DATA_*` offsets and stores runtime state in literal slots at the file end.
- Dependencies, risks, study notes: architecture- and SoC-conditional behavior is dense (`CONFIG_SOC_SAMA7`, `CONFIG_HAVE_AT91_SAM9X60_PLL`, CPU v7). This is the most timing/ordering-sensitive code in the set; study clock-source transitions, saved register slots, and the exact C-side initialization path that preloads the literal pool fields.
