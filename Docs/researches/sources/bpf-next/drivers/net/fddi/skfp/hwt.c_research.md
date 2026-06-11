# Research: sources/bpf-next/drivers/net/fddi/skfp/hwt.c

Source group: `group-002679-4b7ba8dc515b`
Grouped report: `Docs/researches/groups/group-002679-4b7ba8dc515b_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/hwt.c`
Purpose: low-level timer driver for the board timer (82C54-family), exposing start/stop/read/wait helpers in SMT time units.

- Important symbols/functions: `hwt_start`, `hwt_stop`, `hwt_init`, `hwt_restart`, `hwt_read`; PCI-only `hwt_quick_read`, `hwt_wait_time`; `HWT_MAX`.
- Dependencies: uses `ADDR()`, board timer register symbols like `B2_TI_INI`, `B2_TI_CRTL`, `B2_TI_VAL`, timer control bits `TIM_START`, `TIM_STOP`, `TIM_CL_IRQ`, and interrupt source `GET_ISR()/IS_TIMINT`.
- Integration role: maintains `smc->hw.t_start`, `t_stop`, `timer_activ`, giving the higher SMT timer layer a hardware-backed elapsed-time source.
- Risks: unit conversions are implicit and mixed: comments say 16us units for public API, while PCI quick-read path exposes 80ns units. `hwt_wait_time` busy-waits and assumes timer progress semantics from repeated hardware reads.
- Study notes: `hwt_read` stops the timer before reading and handles expiry/wrap by consulting both current count and interrupt status; that behavior matters if higher layers expect monotonic elapsed time.
