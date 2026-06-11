# Research: sources/bpf-next/drivers/video/fbdev/matrox/g450_pll.h

Source group: `group-003487-5a8f85886551`
Grouped report: `Docs/researches/groups/group-003487-5a8f85886551_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/g450_pll.h`
Purpose: public interface for the G450/G550 PLL helper unit. Important symbols: declarations for `matroxfb_g450_setclk()`, `g450_mnp2f()`, and `matroxfb_g450_setpll_cond()`. Dependencies/integration: includes `matroxfb_base.h`; used by DAC and other Matrox initialization code to avoid duplicating PLL logic. Risks/study notes: tiny header, but it exposes hardware-programming helpers that assume caller-provided `matrox_fb_info` state is already populated.
