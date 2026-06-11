# Research: sources/bpf-next/drivers/clocksource/timer-qcom.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-qcom.c`
Implements Qualcomm KPSS/SCSS timers with a DGT-based clocksource and a GPT-based per-CPU oneshot clockevent. Important symbols are `msm_timer_set_next_event()`, the percpu `msm_evt`, `msm_timer_init()`, `msm_dt_timer_init()`, and the `DGT_CLK_CTL_DIV_4` programming; dependencies are OF MMIO/resource parsing, percpu IRQ or regular IRQ flows, sched_clock, and delay-timer registration. Integration role: CPU0’s DGT is used as the system clocksource while GPT0 provides local clockevents, optionally via PPI if `cpu-offset` is present. Risks/study notes: base addresses are manually offset from the mapped region, clock frequency is DT-provided then divided by 4 in software, and the same code path supports both percpu and shared IRQ topologies.
