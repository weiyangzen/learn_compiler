# Research: sources/bpf-next/include/linux/mfd/wm831x/irq.h

Source group: `group-003782-607965c07fc6`
Grouped report: `Docs/researches/groups/group-003782-607965c07fc6_research.md`

## `sources/bpf-next/include/linux/mfd/wm831x/irq.h`
- Purpose: register/bitfield map for the WM831x interrupt controller plus Linux-visible IRQ numbering for subevents exposed by the MFD.
- Important symbols: `WM831X_IRQ_*` enumerates 58 logical IRQs (`WM831X_NUM_IRQS`), spanning thermal, GPIO1-16, ON pin, power-path/PPM, watchdog, RTC, charger, touch, AUXADC/comparators, current sinks, high-current DCDC faults, and undervoltage events.
- Important configuration: register groups are split into top-level interrupt summary bits (`System Interrupts`, `R16400`) and per-bank status/mask registers (`R16401`-`R16405`, masks at `R16408`-`R16413`); `R16407` exposes IRQ pin mode with `WM831X_IRQ_OD` and `WM831X_IM_IRQ`.
- Dependencies/integration: intended for core IRQ-chip code and child WM831x function drivers that need stable logical IRQ IDs and exact register masks for ack/mask/unmask flows.
- Risks: numbering has a gap (`WM831X_IRQ_CHG_OV` = 27, next visible logical IRQ is `WM831X_IRQ_CHG_END` = 29), so consumers must not assume dense status-bank ordering; many names differ only by prefix (`*_INT`, `*_EINT`, `IM_*`), which is easy to misuse in mask vs status code.
- Study notes: understand this as a two-level IRQ hierarchy: summary bits indicate a bank/source class, then bank-specific `*_EINT` bits identify the leaf interrupt; the header is purely declarative and does not define dispatch policy.
