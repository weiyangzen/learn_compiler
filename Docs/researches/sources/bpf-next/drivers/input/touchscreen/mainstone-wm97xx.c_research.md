# Research: sources/bpf-next/drivers/input/touchscreen/mainstone-wm97xx.c

Source group: `group-002035-f7e73b7adfaf`
Grouped report: `Docs/researches/groups/group-002035-f7e73b7adfaf_research.md`

## `sources/bpf-next/drivers/input/touchscreen/mainstone-wm97xx.c`
Purpose: machine-specific accelerated continuous-touch backend for WM97xx codecs on Intel/XScale Mainstone-class systems. Important symbols/config: `cinfo[]` maps codec IDs to continuous sampling codes/rates; module params tune `cont_rate`, `pen_int`, `pressure`, and AC97 slot; `wm97xx_acc_pen_down()` drains AC97 data slots, validates tagged X/Y/pressure samples, and reports them repeatedly per configured reads; `mainstone_mach_ops` registers these callbacks with the generic WM97xx core. Dependencies/integration: depends on `linux/wm97xx.h`, PXA AC97 helpers, CPU-family checks, and WM97xx machine-ops registration via platform `wm97xx-touch`. Risks/study notes: highly platform/codec specific; global module parameters and global `gpiod_irq` mean one policy/shared instance model; the code tolerates repeated identical samples with a retry counter and can fall back from IRQ mode to polling, so behavior under bad AC97 timing is worth tracing.
