# Research: sources/bpf-next/drivers/gpio/gpio-sim.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-sim.c`
- Purpose: full GPIO simulator for testing, combining a platform driver, software-node-described banks, configfs device creation, sysfs per-line controls, and simulated IRQ domains.
- Important symbols/config: `gpio_sim_chip`, bitmaps for request/direction/value/pull, `gpio_sim_apply_pull()` optionally synthesizing pending IRQs, configfs object model (`device` -> `bank` -> `line` -> optional `hog`), `devm_irq_domain_create_sim_full()`.
- Dependencies/integration: configfs creates software-node-backed platform devices named `gpio-sim`; probe enumerates child fwnodes into gpiochips; sysfs groups expose `value` and `pull` for each simulated line.
- Risks: lifecycle complexity is high; “live” devices lock configfs items using depend/undepend; pull changes can trigger IRQ state only if an IRQ mapping already exists; `direction_map` uses inverted semantics (`1` means input).
- Study notes: reserved ranges are modeled by lines with `valid = false`; hogs are expressed as child software nodes with standard GPIO hog properties; debugfs is not involved here, runtime introspection is via sysfs/configfs.
