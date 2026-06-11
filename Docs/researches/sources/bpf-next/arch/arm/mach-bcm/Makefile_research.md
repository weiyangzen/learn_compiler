# Research: sources/bpf-next/arch/arm/mach-bcm/Makefile

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-bcm/Makefile`
- Purpose and role: maps Broadcom Kconfig selections to board/SMP/L2/SMC objects.
- Key symbols/config: conditional objects for each family; notable special cases for `platsmp.o`, `platsmp-brcmstb.o`, `kona_l2_cache.o`, and `bcm_kona_smc.o`.
- Dependencies, risks, study notes: mixed `ifeq` and `obj-$(CONFIG_...)` logic means some SMP objects only build for built-in `y`, not modules. This matters for architecture code but is intentional in arch/arm.
