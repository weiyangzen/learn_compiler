# Research: sources/bpf-next/drivers/clocksource/ingenic-timer.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/ingenic-timer.c`
- Purpose: Ingenic TCU timer driver that uses one TCU channel as a 16-bit clocksource and allocates one one-shot clockevent channel per CPU.
- Important symbols: `struct ingenic_tcu`, `struct ingenic_tcu_timer`, `ingenic_tcu_clocksource_init()`, `ingenic_tcu_setup_cevt()`, `ingenic_tcu_cevt_cb()`, `ingenic_per_cpu_event_handler()`. Channel assignment is driven by `pwm_channels_mask`.
- Dependencies/configuration: depends on `linux/mfd/ingenic-tcu.h` register macros, device-tree compatibles for several SoCs, a regmap from the device node, and hotplug via `cpuhp_setup_state()`. Clock IDs come from `dt-bindings/clock/ingenic,tcu.h`.
- Integration role: `ingenic_tcu_init()` clears `OF_POPULATED`, validates a PWM-reservation mask, assigns free channels to each possible CPU and one more to the clocksource, registers the clocksource, then starts per-CPU clockevents when CPUs come online. A later platform probe only attaches drvdata for PM.
- Risks: hard limit of `0xffff` in `ingenic_tcu_cevt_set_next()` reflects 16-bit hardware; channel allocation assumes enough non-PWM channels exist; interrupt handling is deferred to target CPUs with `smp_call_function_single_async()`, which adds complexity.
- Study notes: the clocksource channel is reset, loaded with `0xffff`, started, and read directly from `TCNT`; the event path uses `TDFR`, zeroes `TCNT`, and enables the channel. Suspend/resume only gates clocks, not full reprogramming.
