# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/Makefile

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/Makefile`
- Purpose: build manifest for the `brcmsmac` softmac driver.
- Important symbols/config: `brcmsmac-y` lists major functional units including MAC80211 interface, ucode loader, PHY layers, DMA, debug, and tracing; `obj-$(CONFIG_BRCMSMAC) += brcmsmac.o`; optional LED support gates `led.o`.
- Dependencies/integration: indicates this driver is an in-tree kernel object built from many internal subsystems plus PHY-specific files under `phy/`.
- Risks: ordering and feature gating are build-time integration points; trace support is built in via `brcms_trace_events.o`.
- Study notes: a good top-level map of module composition for the `brcmsmac` subset.
