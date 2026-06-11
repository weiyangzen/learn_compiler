# Research: sources/bpf-next/drivers/gpio/gpio-adp5585.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-adp5585.c`
- Purpose: GPIO subdriver for ADP5585/ADP5589 keypad/GPIO MFDs, supporting GPIO, pinconf-style bias/drive/debounce, pin usage arbitration, and GPIO IRQ delivery via parent key-event notifications.
- Important symbols/config: `struct adp5585_gpio_chip` abstracts register layout differences between 5585 and 5589, including bank/bit mapping and whether pull-config fields have a hole; GPIO request/free manipulate parent `pin_usage`; IRQ handling uses bitmaps `irq_mask`, `irq_en`, `irq_active_high` plus a notifier callback translating parent key events into nested GPIO IRQs.
- Dependencies/integration/risk/study notes: relies on parent `struct adp5585_dev`, regmap, platform ID `driver_data`, and blocking notifier chain registration; IRQ support is edge-only (`IRQ_TYPE_EDGE_BOTH` accepted, active-high state selects rising vs falling); study both the event-to-GPIO offset mapping and the pin reservation path because GPIO and keypad functions share pins.
