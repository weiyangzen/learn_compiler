# Research: sources/bpf-next/drivers/power/supply/da9150-charger.c

Source group: `group-003105-f926060856c1`
Grouped report: `Docs/researches/groups/group-003105-f926060856c1_research.md`

## `sources/bpf-next/drivers/power/supply/da9150-charger.c`
- DA9150 charger driver that registers separate USB and battery supplies, sourcing live measurements from named IIO channels and charger state from PMIC status/control registers, with OTG mode support through USB PHY notifications.
- The main logic is in `da9150_charger_get_prop()`, `da9150_charger_battery_get_prop()`, `da9150_charger_vbus_irq()`, and `da9150_charger_otg_work()`: USB properties are mostly IIO-backed, while battery status/health/type/current/voltage limits are decoded from `STATUS_*` and `PPR_CHGCTRL_*` registers.
- Dependencies include DA9150 core/reg helpers, IIO channel names (`CHAN_IBUS`, `CHAN_VBUS`, `CHAN_TJUNC`, `CHAN_VBAT`), optional USB2 PHY notifier registration, and four named IRQs; risks are unchecked raw register-read failures, concurrent OTG/VBUS/IRQ state changes with no explicit serialization, and manual IRQ lifecycle management outside devm.
