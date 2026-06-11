# Research: sources/bpf-next/drivers/extcon/extcon-max8997.c

Source group: `group-001285-4b70837d856e`
Grouped report: `Docs/researches/groups/group-001285-4b70837d856e_research.md`

## `sources/bpf-next/drivers/extcon/extcon-max8997.c`
Purpose: MAX8997 MUIC extcon driver mapping MUIC ADC and charger states to USB/host/charger/MHL/dock/jig extcon notifications.

Important symbols/configuration:
- `struct max8997_muic_info` stores status bytes, previous ADC/charger type, work items, platform routing defaults (`path_usb`, `path_uart`), and optional platform init data.
- `muic_irqs[]` enumerates both MUIC and PMIC charger-related IRQs; probe maps them through `max8997->irq_domain`.
- `max8997_muic_set_path()` writes `CONTROL1/2` for switch routing and low-power/charge-pump enable.
- `max8997_muic_get_cable_type()` decodes either ADC or charger type and uses previous-type caching for detach interpretation.
- `max8997_muic_adc_handler()` handles host, MHL, USB device, dock, and jig-UART; many accessory/button types are explicitly ignored with `-EAGAIN`.
- `max8997_muic_chg_handler()` emits charger extcon states and conditionally routes USB-device mode when charger type is USB and ADC is open.

Dependencies/integration:
- Uses MAX8997 helper APIs (`max8997_bulk_read`, `max8997_update_reg`, `max8997_write_reg`) rather than raw regmap.
- Platform data can preload MUIC registers and override USB/UART routing plus boot-time cable-detect delay.
- Registers extcon device and reports state through extcon core.

Risks:
- A number of setup calls ignore return values (`max8997_muic_set_debounce_time()`, some platform init writes).
- IRQ work uses `info->irq` as the last-seen IRQ; rapid IRQ coalescing before work runs could compress multiple causes into one path.
- Many accessory codes are intentionally unimplemented, so feature completeness is board-specific.
- `pre_charger_type` exists in `struct max8997_muic_info` but is unused in visible code.

Study notes:
- Compare with `extcon-max77843.c`: the overall attach/detach caching pattern is similar, but MAX8997 relies more on platform data and simpler combined-state decoding.
- Cold-plug detection is deferred via `wq_detcable` after probe to emit initial uevents.
