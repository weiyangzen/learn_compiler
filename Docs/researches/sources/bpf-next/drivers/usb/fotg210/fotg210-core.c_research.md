# Research: sources/bpf-next/drivers/usb/fotg210/fotg210-core.c

Source group: `group-003412-80c6ed1359e2`
Grouped report: `Docs/researches/groups/group-003412-80c6ed1359e2_research.md`

## `sources/bpf-next/drivers/usb/fotg210/fotg210-core.c`
- Purpose: central probe/remove dispatcher for the Faraday FOTG210 dual-role controller, plus Gemini-specific PHY/VBUS setup.
- Important symbols/configuration: role register bits `FOTG210_RR_ID`/`FOTG210_RR_CROLE`, Gemini global-misc register bits, `fotg210_gemini_init()`, exported `fotg210_vbus()`, `fotg210_probe()`, and platform driver/module init/exit.
- Dependencies: platform resource mapping, optional clock enable, syscon/regmap for Gemini, `usb_get_dr_mode()`, and external role implementations `fotg210_hcd_probe/remove/init/cleanup` and `fotg210_udc_probe/remove`.
- Integration role: owns hardware discovery/common setup, chooses host vs peripheral path from DT `dr_mode`, and applies board/SoC policy for Gemini VBUS/mini-A/B wiring.
- Risks: Gemini port detection is hardcoded from MMIO base addresses, so it is platform-specific rather than abstract. Probe only logs when hardware role register disagrees with configured mode; it still proceeds, so mismatched firmware/hardware policy may fail later.
- Study notes: this file is orchestration, not transfer logic. The key thing to track is the separation between generic dual-role probe policy and Gemini-specific sideband control via syscon.
