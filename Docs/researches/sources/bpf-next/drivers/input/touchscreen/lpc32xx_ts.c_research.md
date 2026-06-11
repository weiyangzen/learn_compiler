# Research: sources/bpf-next/drivers/input/touchscreen/lpc32xx_ts.c

Source group: `group-002035-f7e73b7adfaf`
Grouped report: `Docs/researches/groups/group-002035-f7e73b7adfaf_research.md`

## `sources/bpf-next/drivers/input/touchscreen/lpc32xx_ts.c`
Purpose: driver for the LPC32xx on-chip touchscreen controller, configuring LRADC-style sampling/FIFO hardware and translating FIFO batches into single-touch events. Important symbols/config: register macros define controller programming; `lpc32xx_setup_tsc()` enables the clock, sets FIFO depth, timing, sample rates, and auto-capture; `lpc32xx_ts_interrupt()` drains up to four samples, rejects overflow, averages the middle two samples, and uses the pen-level bit for press/release. Dependencies/integration: platform MMIO resource, clock framework, IRQ, optional OF match, and standard input open/close hooks to power the controller only while in use. Risks/study notes: sample interpretation assumes four samples and valid last-sample pen state; a comment shows a dead read-modify-write local assignment in `setup_tsc()` before `tmp` is overwritten; suspend/resume behavior depends on `input_device_enabled()` and wakeup configuration rather than unconditional hardware restore.
