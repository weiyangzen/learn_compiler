# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/aiutils.c

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/aiutils.c`
- Purpose: BCMA/AI interconnect utility layer for `brcmsmac`, handling chipcommon discovery, clock/power setup, chip register access, and device-removed detection.
- Important symbols/config: `ai_attach()/ai_detach()` manage `struct si_info`; `ai_buscore_setup()` reads chipcommon/PMU capabilities; `ai_cc_reg()` is a masked read-modify-read helper; `ai_clkctl_init()`, `ai_clkctl_fast_pwrup_delay()`, and `ai_clkctl_cc()` implement clock control; `ai_epa_4313war()` toggles GPIO for external PA.
- Dependencies/integration: built on BCMA core accessors, chipcommon register offsets/macros, PMU helpers from `pmu.h`, and the public `si_pub/si_info` contract from `aiutils.h`.
- Risks: hardware-facing code is register- and revision-sensitive; many chip-specific constants are defined locally, but only a subset is used in the visible functions; `ai_slowclk_src()` is stubbed to always return XTAL, which may be intentional simplification for supported hardware.
- Study notes: most of the file is register/bitfield cataloging; the active control flow is concentrated in attach/clock helpers near the bottom.
