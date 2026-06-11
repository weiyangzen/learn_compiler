# Research: sources/bpf-next/drivers/pmdomain/apple/Kconfig

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/apple/Kconfig`
Purpose: Kconfig for Apple PMGR power-state support. Important symbols/configuration: `APPLE_PMGR_PWRSTATE`, depending on `PM` and selecting `REGMAP`, `MFD_SYSCON`, `PM_GENERIC_DOMAINS`, and `RESET_CONTROLLER`. Dependencies: Apple architecture or `COMPILE_TEST`. Integration role: exposes the single Apple PMGR driver that combines genpd and reset-controller functionality. Risks: none at runtime from this file. Study notes: the help text already hints that PMGR is both power management and reset plumbing.
