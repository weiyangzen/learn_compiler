# Research: sources/bpf-next/drivers/power/supply/cpcap-charger.c

Source group: `group-003105-f926060856c1`
Grouped report: `Docs/researches/groups/group-003105-f926060856c1_research.md`

## `sources/bpf-next/drivers/power/supply/cpcap-charger.c`
- Motorola CPCAP PMIC charger driver that registers a `usb` `power_supply`, drives CPCAP charger/VBUS registers through `regmap`, and uses delayed work for both charger detection (`detect_work`) and reverse-VBUS/OTG handling (`vbus_work`).
- Core symbols are `struct cpcap_charger_ddata`, the CRM/VUSBC bitfield macros, IIO channel slots, and the state machine in `cpcap_usb_detect()`, which reads CPCAP interrupt status, checks VBUS/battery presence, clamps requested voltage/current to hardware encodings, and enables/disables charging or VBUS sourcing.
- Integration depends on a parent CPCAP regmap, named IIO channels, optional mode GPIOs, named platform IRQs, a `battery` power-supply peer looked up by name, and `omap_usb2_set_comparator()`; main risks are hardcoded register tables, silent `0` fallback on IIO read failures, and concurrent work/IRQ state transitions without explicit locking.
