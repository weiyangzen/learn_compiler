# Research: sources/bpf-next/drivers/extcon/extcon-rt8973a.c

Source group: `group-001285-4b70837d856e`
Grouped report: `Docs/researches/groups/group-001285-4b70837d856e_research.md`

## `sources/bpf-next/drivers/extcon/extcon-rt8973a.c`
Purpose: Richtek RT8973A MUIC extcon driver that decodes cable/charger/jig events from I2C registers and maps them to extcon USB/host/DCP/JIG notifications.

Important symbols/configuration:
- `struct rt8973a_muic_info` holds regmap, regmap IRQ chip data, per-interrupt flags, register init table, delayed cold-plug detection, and an `auto_config` flag controlling whether manual switch routing is skipped.
- `rt8973a_reg_data[]` provides default CONTROL1 bring-up bits.
- `rt8973a_muic_get_cable_type()` combines `ADC` and `DEV1` to disambiguate open/USB/TA cases.
- `rt8973a_muic_cable_handler()` is the central mapper from event type plus decoded cable type to extcon ID and DM/DP switch configuration. It handles OTG host, DCP charger, JIG USB/UART, USB device, and ignores many unsupported/audio/reserved types.
- `rt8973a_muic_irq_handler()` translates virqs into boolean work flags (`irq_attach`, `irq_detach`, `irq_ovp`, `irq_otp`) and schedules process-context handling.

Dependencies/integration:
- Depends on register/IRQ constants from local header `extcon-rt8973a.h`.
- Uses regmap IRQ domain over the chip’s shared interrupt line, then requests threaded IRQs for each virtual IRQ.
- Exports extcon USB, USB host, USB SDP, USB DCP, and JIG.

Risks:
- `prev_cable_type` is a static local in `rt8973a_muic_cable_handler()`, so detach history is shared across all instances, not per-device.
- Probe queues delayed detection before calling `rt8973a_init_dev_type()`, so state sampling could race initialization on a very fast workqueue schedule.
- Many register writes in init path ignore return values.

Study notes:
- `auto_config` alters hardware-switch behavior significantly: with auto-configuration enabled, `rt8973a_muic_set_path()` becomes a no-op.
- OVP/OTP are modeled as forced detach events of the last seen cable.
