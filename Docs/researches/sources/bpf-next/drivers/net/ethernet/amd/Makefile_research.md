# Research: sources/bpf-next/drivers/net/ethernet/amd/Makefile

Source group: `group-002385-5752d34e8874`
Grouped report: `Docs/researches/groups/group-002385-5752d34e8874_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/Makefile`
- Purpose: object build map for AMD Ethernet drivers.
- Important symbols/configuration: `obj-$(CONFIG_...)` entries connect Kconfig symbols to object files/directories; `7990.o` is linked only with `hplance` and `mvme147`, showing it is a shared helper rather than a standalone driver.
- Dependencies: directly mirrors Kconfig symbol names and directory structure (`xgbe/`, `pds_core/`).
- Integration role: the concrete build-time linkage layer between configuration and compiled driver objects.
- Risks: limited logic, but pairing mistakes here would silently omit shared code or duplicate linkage.
- Study notes: useful for confirming which drivers consume `7990.c` and for separating single-file drivers from subdirectory-based subsystems like `xgbe` and `pds_core`.
