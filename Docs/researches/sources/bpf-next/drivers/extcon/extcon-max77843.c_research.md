# Research: sources/bpf-next/drivers/extcon/extcon-max77843.c

Source group: `group-001285-4b70837d856e`
Grouped report: `Docs/researches/groups/group-001285-4b70837d856e_research.md`

## `sources/bpf-next/drivers/extcon/extcon-max77843.c`
Purpose: platform extcon driver for Maxim MAX77843 MUIC, translating MUIC ADC/charger/ground-detect state into extcon events and MUIC/charger register programming.

Important symbols/configuration:
- `struct max77843_muic_info` holds cached status bytes, previous cable classifications, IRQ work flags, delayed boot-time detection work, and shared `max77693_dev` regmaps.
- `max77843_extcon_cable[]` exposes USB, host, multiple charger classes, MHL, dock, and jig.
- `max77843_muic_regmap_config`, `max77843_muic_irq[]`, and `max77843_muic_irq_chip` build a regmap-backed IRQ domain on MUIC INT1-INT3.
- `max77843_muic_get_cable_type()` is the main decoder. It uses cached `STATUS1/2` bits plus remembered previous state to distinguish attach vs detach and to synthesize combined GND types (`USB_HOST`, `MHL`, with/without VBUS).
- `max77843_muic_set_path()` programs `CONTROL1/2` to switch MUIC routing and low-power/cpen behavior; `nobccomp` disables BC1.2 auto behavior for dock cases.
- `max77843_charger_set_otg_vbus()` toggles charger OTG boost on host attach.

Dependencies/integration:
- Depends on parent MFD plumbing from `max77693-common.h`/`max77843-private.h`, especially `regmap_muic`, `regmap_chg`, shared IRQ, and MUIC register definitions.
- Integrates with extcon core through `extcon_set_state_sync()`.
- Probe creates a dummy MUIC I2C client, regmap, regmap IRQ chip, extcon device, then schedules delayed initial cable detection.

Risks:
- Several register writes ignore return values (`max77843_charger_set_otg_vbus()`, some debounce/path setup calls in probe), so hardware init failures can be silent.
- IRQ handler linearly searches `max77843_muic_irqs[]`; unknown IRQ still schedules work.
- Unsupported accessory ADC values return `-EAGAIN`/`-EINVAL`, so logs can be noisy on boards with unhandled accessories.
- Detach semantics rely on `prev_*` caches; any stale cache after unexpected register transitions could misreport disconnect type.

Study notes:
- Read `max77843_muic_adc_handler()` and `max77843_muic_chg_handler()` together: ADC decides accessory/dock/jig/MHL/host, charger path decides USB SDP/CDP/DCP/fast/slow and dock/GND charger overlays.
- Boot behavior matters: probe disables MUIC auto-detection bits, sets debounce, optionally forces UART for JIG-UART-OFF before full IRQ setup, then performs delayed cold-plug detection.
