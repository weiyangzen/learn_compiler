# Research: sources/bpf-next/drivers/gpio/gpio-mockup.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-mockup.c`
- Purpose: software-only GPIO test driver that creates mock GPIO chips, simulated IRQ domains, and debugfs controls for line pull/value behavior.
- Important symbols/configuration: module params `gpio_mockup_ranges` and `gpio_mockup_named_lines`; per-line state in `struct gpio_mockup_line_status`; debugfs files per line; IRQ simulation through `devm_irq_domain_create_sim()`.
- Dependencies/integration: platform driver plus module-init code that registers synthetic platform devices backed by software nodes and properties (`chip-label`, `gpio-base`, `nr-gpios`, optional line names).
- Risks/study notes: debugfs writes change the simulated pull, not necessarily the driven value; IRQ generation is edge-simulated when pull changes on requested input lines; module parameter semantics are nontrivial, especially when a fixed base is provided.
