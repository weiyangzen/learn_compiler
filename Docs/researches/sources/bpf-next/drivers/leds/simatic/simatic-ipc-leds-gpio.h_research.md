# Research: sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds-gpio.h

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds-gpio.h`
- Purpose: Shared header for the Simatic GPIO LED helpers.
- Important symbols/config: declarations for `simatic_ipc_leds_gpio_probe()` and `_remove()`.
- Dependencies/integration: assumes includers already pulled in `struct platform_device` and `struct gpiod_lookup_table` definitions.
- Risks/study notes: very small surface area; the helper contract is pointer-based and does not document whether `table_extra` may be `NULL`, even though wrappers use both forms.
