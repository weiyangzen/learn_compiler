# Research: sources/bpf-next/drivers/video/fbdev/geode/lxfb.h

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/geode/lxfb.h`
- Register/ABI header for Geode LX framebuffer support; defines `struct lxfb_par`, output flags (`OUTPUT_CRT`, `OUTPUT_PANEL`), register save areas, and inline MMIO accessors.
- Important configuration details include `lx_get_pitch()` (8-byte pitch alignment), expanded DC/VP register maps, palette/filter/coefficient save buffers, and MSR bitfields for dot PLL, output selection, and spare tuning knobs.
- Integration role: this is the shared contract used by `lxfb_core.c` and `lxfb_ops.c`; the suspend/resume logic depends on the large saved register arrays declared here.
