# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/aiutils.h

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/aiutils.h`
- Purpose: exports the AI interconnect abstraction and a large set of SoC/clock constants to the rest of `brcmsmac`.
- Important symbols/config: `struct si_pub` and `struct si_info`; register/clock constants such as `SI_CORE_SIZE`, `CCS_*`, and frequency bounds; APIs `ai_attach`, `ai_cc_reg`, `ai_clkctl_*`, `ai_deviceremoved`, `ai_epa_4313war`.
- Dependencies/integration: ties upper driver code to BCMA and PCI concepts while hiding concrete storage in `si_info`.
- Risks: this header is effectively hardware ABI for the rest of the driver; many inline getters assume `sih` points to a valid attached object.
- Study notes: use this as the reference for the public surface of `aiutils.c`; most constants are consumed by low-level MAC/PHY code.
