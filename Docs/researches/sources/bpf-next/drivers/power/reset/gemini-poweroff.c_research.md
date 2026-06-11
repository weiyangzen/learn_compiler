# Research: sources/bpf-next/drivers/power/reset/gemini-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/gemini-poweroff.c`
Purpose: Gemini power-management controller driver handling both the power button IRQ path and actual shutdown command.

Important symbols/config: probe validates controller ID `GEMINI_PWC_ID`, enables the controller so button presses route through Linux, clears stale IRQs, and installs an IRQ handler that calls `orderly_poweroff(true)` for RTC or power-button events. `gemini_poweroff()` writes `GEMINI_CTRL_SHUTDOWN`.

Dependencies/integration: MMIO, IRQ, OF compatible `cortina,gemini-power-controller`, and poweroff sys_off handler.

Risks/study notes: startup busy-waits until status clears; if hardware misbehaves, probe can spin; infrared-triggered events are explicitly ignored.
