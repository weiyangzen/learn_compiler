# Research: sources/bpf-next/drivers/gpio/gpio-hisi.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-hisi.c`
- Purpose: HiSilicon platform GPIO controller driver using `gpio_generic_chip`, with optional per-line IRQ support and debounce configuration.
- Important symbols/configuration: register offsets for set/clear style MMIO programming; `struct hisi_gpio`; `hisi_gpio_set_config()` only supports `PIN_CONFIG_INPUT_DEBOUNCE`; `hisi_gpio_irq_set_type()` programs edge/level polarity plus special dual-edge registers; probe insists on exactly one child node and uses child `ngpios`.
- Dependencies/integration: platform driver with ACPI (`HISI0184`) and OF (`hisilicon,ascend910-gpio`) matching; relies on generic GPIO helpers, gpio irqchip plumbing, child firmware node properties, and parent platform IRQ.
- Risks/study notes: driver assumes a single port/controller child and silently clamps line count to 32; dual-edge configuration has hardware priority quirks handled explicitly; `irq > 0` gates irq init, so IRQ 0 is treated as absent; worth tracing how child-node enumeration maps to future multi-port variants.
