# Research: sources/bpf-next/drivers/video/fbdev/ffb.c

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/ffb.c`
Accelerated fbdev driver for Sun Creator/Elite3D hardware on SBUS/UPA. The file defines the full FFB register layout (`struct ffb_fbc`, `struct ffb_dac`), cached state in `struct ffb_par`, FIFO/busy waiting helpers, accelerated `fillrect`/`copyarea`/`imageblit`, DAC blanking/cursor handling, SBUS mmap/ioctl glue, and OF-based probe/remove. Integration role is a hardware-heavy fbdev implementation with SBUS helper dependencies; study notes are that `pan_display()` is really used as a “switch back from graphics mode” hook, and most drawing avoids `screen_base` in favor of command FIFO programming.
