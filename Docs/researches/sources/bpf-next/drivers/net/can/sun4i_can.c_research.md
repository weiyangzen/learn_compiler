# Research: sources/bpf-next/drivers/net/can/sun4i_can.c

Source group: `group-002360-f4d03e996b33`
Grouped report: `Docs/researches/groups/group-002360-f4d03e996b33_research.md`

## `sources/bpf-next/drivers/net/can/sun4i_can.c`
- Purpose: platform CAN driver for Allwinner SUN4I/SUN7I/R40/D1 controllers using MMIO registers and a simple single-buffer TX/RX model.
- Important symbols/config: register/bit definitions for mode, command, status, interrupts; variant quirks via `struct sun4ican_quirks`; mode helpers `set_normal_mode()` / `set_reset_mode()`; main paths `sun4i_can_start()`, `sun4i_can_interrupt()`, `sun4ican_probe()`.
- Dependencies/integration: integrates with Linux CAN core, platform resources, optional reset control, clock management, OF match data, and basic ethtool timestamp-info exposure.
- Risks/study notes: ISR loops up to `SUN4I_CAN_MAX_IRQ`; RX uses direct register reads without rx-offload; data overrun handling resets the controller in-place; D1 differs only by acceptance-filter register offsets in the visible code.
