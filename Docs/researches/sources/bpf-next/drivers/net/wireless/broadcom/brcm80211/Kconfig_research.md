# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/Kconfig

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/Kconfig`
- Purpose: top-level configuration for modern Broadcom `brcm80211` drivers.
- Important symbols/config: `BRCMUTIL`, `BRCMSMAC`, `BRCMSMAC_LEDS`, `BRCM_TRACING`, `BRCMDBG`, plus inclusion of `brcmfmac/Kconfig`.
- Dependencies/integration: `BRCMSMAC` depends on `MAC80211` and `BCMA`; tracing/debug options fan out into both `brcmsmac` and `brcmfmac` builds.
- Risks: enabling `BRCMDBG` changes compile flags (`-DDEBUG` in Makefiles) and can pull in coredump support for `BRCMFMAC`.
- Study notes: this file is the build-time split between SoftMAC (`brcmsmac`) and FullMAC (`brcmfmac`) families.
