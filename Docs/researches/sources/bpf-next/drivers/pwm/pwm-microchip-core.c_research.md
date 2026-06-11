# Research: sources/bpf-next/drivers/pwm/pwm-microchip-core.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-microchip-core.c`
- Purpose: driver for Microchip FPGA corePWM soft IP, with optional shadow-register synchronization.
- Important symbols/config: period is globally shared via `PRESCALE` and `PERIOD`; duty is expressed as `POSEDGE`/`NEGEDGE` rather than percentage; `sync_update_mask` and `update_timestamp` track channels whose writes only take effect next cycle.
- Dependencies/integration: one enabled clock, MMIO region, DT property `microchip,sync-update-mask`, 16 PWM channels.
- Risks/study notes: 0% duty is modeled by pushing one edge out of range because equal posedge/negedge does not mean constant output; period cannot change while other channels are enabled; readback may need to sleep until a pending sync update has landed.
