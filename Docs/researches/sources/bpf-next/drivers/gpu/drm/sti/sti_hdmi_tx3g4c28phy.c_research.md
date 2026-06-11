# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_hdmi_tx3g4c28phy.c

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_hdmi_tx3g4c28phy.c`
Implements the TX3G4C28 HDMI PHY backend used by `sti_hdmi.c`. The critical logic is PLL divider selection from `plldividers[]` based on TMDS rate, plus optional serializer tuning from `hdmiphy_config[]`. `sti_hdmi_tx3g4c28phy_start()` powers/configures the PLL, waits for `HDMI_STA_DLL_LCK` via the HDMI interrupt waitqueue, then programs serializer termination/current settings; `stop()` powers it down and again waits for lock state transition. Dependencies: `sti_hdmi` register read/write helpers and shared waitqueue/event flag. Risks: supported TMDS range tops out at 340 MHz; wait timeouts only log and return false/continue, so upstream sequencing needs to react correctly.
