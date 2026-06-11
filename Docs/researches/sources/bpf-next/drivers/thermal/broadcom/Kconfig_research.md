# Research: sources/bpf-next/drivers/thermal/broadcom/Kconfig

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/thermal/broadcom/Kconfig`
- Purpose: Kconfig menu for Broadcom thermal drivers.
- Important symbols/config: `BCM2711_THERMAL`, `BCM2835_THERMAL`, `BRCMSTB_THERMAL`, `BCM_NS_THERMAL`, `BCM_SR_THERMAL`, with architecture and framework dependencies.
- Dependencies/integration: each symbol maps to one of the Broadcom driver sources in the sibling directory; some require `THERMAL_OF`, some `MFD_SYSCON`, some only basic platform support.
- Risks/study notes: defaults differ by platform family (`default y` or `default ARCH_*` for some symbols), so build enablement may vary across Broadcom targets without explicit user selection.
