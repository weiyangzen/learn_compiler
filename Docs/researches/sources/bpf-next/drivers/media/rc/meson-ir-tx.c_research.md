# Research: sources/bpf-next/drivers/media/rc/meson-ir-tx.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/meson-ir-tx.c`
Purpose: platform driver for Amlogic Meson IR transmit hardware, exposing an `RC_DRIVER_IR_RAW_TX` device. Important symbols are register definitions, `struct meson_irtx`, modulation setup via `meson_irtx_set_mod()`, FIFO encoding helpers for pulses/spaces, IRQ-driven FIFO refill, and runtime carrier/duty-cycle setters. Dependencies are platform/OF/clk/IRQ APIs plus rc-core TX hooks. Risks/study notes: `meson_irtx_check_buf()` enforces maximum encodable durations based on hardware timebases, and transmission completion is IRQ/completion-based, so buffer ownership and timeout behavior are the key areas to study.
