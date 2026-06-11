# Research: sources/bpf-next/drivers/video/fbdev/geode/video_gx.c

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/geode/video_gx.c`
- GX video-processor backend used by the Geode GX driver: selects PLL tables based on CPU stepping, configures CRT/TFT output registers and MSRs, and handles blanking.
- Important functions are `gx_set_dclk_frequency()`, `gx_configure_tft()`, `gx_configure_display()`, and `gx_blank_display()`; dependencies include `gxfb.h`, `asm/msr.h`, and `linux/cs5535.h`.
- Risks/study notes: `PREDIV2` is visibly defined to the POSTDIV3 bit, which looks like a typo-level hardware bug risk; TFT setup relies on undocumented/hardcoded values (`0x0F100000`, `FP_DFC_NFI`); comments around gamma in `gx_configure_display()` do not read cleanly against the `VP_MISC_GAM_EN` write.
