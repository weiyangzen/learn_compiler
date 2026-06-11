# Research: sources/bpf-next/drivers/staging/greybus/gpio.c

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/gpio.c`
- Purpose: GPIO bridge driver over gbphy, exposing Greybus GPIO lines as a Linux `gpio_chip` plus IRQ domain/chip.
- Important symbols: `struct gb_gpio_controller` owns connection, per-line cache, `gpio_chip`, `irq_chip`, and irq lock; per-line state is in `struct gb_gpio_line`; `gb_gpio_request_handler()` converts Greybus IRQ events into Linux IRQ dispatch.
- Configuration/protocol details: line count is queried dynamically; GPIOs are activated per request and deactivated per free; IRQ type/mask changes are staged in software (`*_pending`) and flushed in `gb_gpio_irq_bus_sync_unlock()`.
- Dependencies/integration: built on gbphy, Greybus GPIO protocol operations, Linux GPIO subsystem, IRQ domain helpers, and gbphy runtime PM.
- Risks: unsolicited IRQ validation checks `event->which > ggc->line_max`, which is correct only because lines are indexed `0..line_max`; activation holds runtime PM until deactivation, so leaked GPIO requests pin power; type/mask operations log failures but still clear pending flags, so software state can diverge from hardware.
- Study notes: the two-phase connection enable (`enable_tx` before setup, full `enable` before registration) is a repeated Greybus pattern for drivers that must avoid incoming events during partial initialization.
