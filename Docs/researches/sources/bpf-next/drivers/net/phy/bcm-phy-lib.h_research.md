# Research: sources/bpf-next/drivers/net/phy/bcm-phy-lib.h

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/bcm-phy-lib.h`
- Purpose: public header for the Broadcom PHY helper library, exposing register aliases, inline selector helpers, function prototypes, and optional PTP stub wiring.
- Important symbols: `MISC_ADDR()` family for 28nm analog tuning registers, inline `bcm_phy_write/read_exp_sel()` selectors, and the exported helper prototypes used by `bcm-cygnus.c` and likely other Broadcom drivers outside this prompt.
- Dependencies/integration: ties together `brcmphy.h`, phylib, interrupt types, and optional `CONFIG_BCM_NET_PHYPTP` support through real or stubbed probe/config/stop functions.
- Risks/study notes: this header is the contract surface for Broadcom PHY reuse. When studying call chains, use it to distinguish generic helpers from model-specific code in the individual drivers.
