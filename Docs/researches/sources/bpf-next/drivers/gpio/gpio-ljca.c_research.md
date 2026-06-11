# Research: sources/bpf-next/drivers/gpio/gpio-ljca.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-ljca.c`
- Purpose: GPIO and IRQ driver for Intel La Jolla Cove Adapter USB-attached GPIO functionality using LJCA command packets.
- Important symbols/configuration: packet format is `struct ljca_gpio_packet`; separate transfer commands exist for config/read/write/irq mask; `connect_mode[]` caches per-pin bias/interrupt mode bits; IRQs are delivered asynchronously via `ljca_register_event_cb()` and re-enabled later in workqueue context.
- Dependencies/integration: auxiliary driver `"usb_ljca.ljca-gpio"`; depends on `struct ljca_gpio_info` platform data, USB-side `ljca_transfer()`, and event callback registration.
- Risks/study notes: direction state is tracked in `output_enabled` bitmap rather than read from hardware; IRQ unmask/mask only changes software bitmaps until `irq_bus_sync_unlock()` pushes state; workqueue re-enables IRQs after events, so lost-event behavior depends on firmware semantics.
