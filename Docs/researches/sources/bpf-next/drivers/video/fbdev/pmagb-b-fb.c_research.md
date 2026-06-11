# Research: sources/bpf-next/drivers/video/fbdev/pmagb-b-fb.c

Source group: `group-003494-0b98984e28c4`
Grouped report: `Docs/researches/groups/group-003494-0b98984e28c4_research.md`

## `sources/bpf-next/drivers/video/fbdev/pmagb-b-fb.c`
- Purpose: TurboChannel PMAGB-B “Smart Frame Buffer” driver that reads live timing parameters from hardware and exposes a fixed 8bpp pseudocolor framebuffer.
- Important symbols/configuration: private state `struct pmagbbfb_par` with oscillator measurements `osc0`/`osc1`; helpers `sfb_write/read`, `dac_write/read`, `gp0_write`; runtime initialization in `pmagbbfb_screen_setup()` and `pmagbbfb_osc_setup()`.
- Dependencies: TurboChannel bus, `video/pmagb-b-fb.h`, BT459 register model, delay/polling APIs.
- Integration role: unlike the other DEC TC drivers here, it derives visible mode timings and pixel clock from controller registers and oscillator counting instead of hardcoding a full mode.
- Risks: oscillator detection uses polling loops and heuristic matching against a fixed frequency table; framebuffer base comes from `SFB_REG_VID_BASE`, so visible memory is a window into the mapped aperture rather than the whole region; there is no validation beyond basic register reads.
- Study notes: the driver measures both oscillators relative to TC bus speed, picks whether `osc1` is materially distinct, programs `pixclock` from the selected source, and reports both measured frequencies in logs.
