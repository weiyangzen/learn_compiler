# Research: sources/bpf-next/drivers/input/misc/da9055_onkey.c

Source group: `group-002022-9091d7452fe9`
Grouped report: `Docs/researches/groups/group-002022-9091d7452fe9_research.md`

## `sources/bpf-next/drivers/input/misc/da9055_onkey.c`
- Purpose/flow: DA9055 onkey platform driver; IRQ reports `KEY_POWER` press immediately, then delayed work polls `DA9055_REG_STATUS_A` until `DA9055_NOKEY_STS` clears and reports release.
- Key symbols/config/deps/study: `struct da9055_onkey`, `da9055_onkey_query()`, `request_threaded_irq(... IRQF_TRIGGER_HIGH | IRQF_ONESHOT ...)`, and a 10 ms delayed poll are central; it depends on the DA9055 MFD core and input subsystem. Risk/study note: probe and remove derive the IRQ differently (`platform_get_irq_byname()` vs. `regmap_irq_get_virq()`), which is worth tracing against the parent MFD registration.
