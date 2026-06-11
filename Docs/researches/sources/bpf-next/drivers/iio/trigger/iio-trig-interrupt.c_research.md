# Research: sources/bpf-next/drivers/iio/trigger/iio-trig-interrupt.c

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/iio/trigger/iio-trig-interrupt.c`
- **Purpose:** Generic platform-driver wrapper that turns an IRQ resource into an IIO trigger.
- **Key symbols:** `iio_interrupt_trigger_probe()` allocates a trigger named `irqtrig%d`, requests the IRQ with the platform-supplied trigger flags, and registers it; ISR `iio_interrupt_trigger_poll()` just calls `iio_trigger_poll()`.
- **Dependencies:** platform resources, IRQ core, IIO trigger core.
- **Integration role:** Lets non-IIO platform devices or board code expose a bare interrupt as a reusable trigger source.
- **Risks / study notes:** The trigger has no extra validation or rate control; behavior is entirely edge/level-driven by the underlying IRQ line. IRQs are requested as shared.
