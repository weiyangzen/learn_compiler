# Research: sources/bpf-next/drivers/power/supply/mp2629_charger.c

Source group: `group-003107-1df4ed921749`
Grouped report: `Docs/researches/groups/group-003107-1df4ed921749_research.md`

## `sources/bpf-next/drivers/power/supply/mp2629_charger.c`
Purpose: platform charger driver for the MP2629 MFD, exposing separate USB-input and battery `power_supply` devices plus a sysfs control for battery impedance compensation. `struct mp2629_charger` ties together a parent regmap, regmap fields for programmable limits, IIO channels for measured voltages/currents, cached fault/status, and IRQ-driven notifications; the `props[]` table drives generic get/set helpers for register-backed limits. Battery properties mix ADC reads, register-backed configuration, and coarse derived capacity `(battery_voltage / charge_voltage_limit)`; USB properties expose source type, input limits, and measured input values. Integration spans MFD regmap sharing, IIO consumers, threaded IRQ handling, and attribute groups.

Risks/study notes: several status decodes compare shifted bitfields to literals like `0x10`/`0x11`, which looks suspicious because the field width appears smaller; that logic deserves verification. Health reporting prioritizes cached `charger->fault` without always clearing it on later good states, so once a fault is latched the exposed health may remain stale until another IRQ path updates it.
