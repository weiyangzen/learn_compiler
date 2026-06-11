# Research: sources/bpf-next/arch/arm/mach-bcm/Kconfig

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-bcm/Kconfig`
- Purpose and role: large architecture menu covering Broadcom mobile, iProc, BCM283x/Raspberry Pi, STB, and BCA ARM SoCs.
- Key symbols/config: top-level `ARCH_BCM`, subfamilies such as `ARCH_BCM_CYGNUS`, `ARCH_BCM_NSP`, `ARCH_BCM2835`, `ARCH_BRCMSTB`, `ARCH_BCMBCA`, plus mobile/SMP/L2-cache/SMC feature toggles.
- Dependencies, risks, study notes: Kconfig drives which bringup files and SMP/L2/secure-monitor helpers are compiled. Study `select` chains carefully because platform behavior is fragmented by family.
