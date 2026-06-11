# Research: sources/bpf-next/include/linux/mfd/wm831x/auxadc.h

Source group: `group-003781-a9985030d8a6`
Grouped report: `Docs/researches/groups/group-003781-a9985030d8a6_research.md`

## `sources/bpf-next/include/linux/mfd/wm831x/auxadc.h`
- Purpose: WM831x auxiliary ADC/comparator register definitions plus public ADC read APIs.
- Important symbols: AUXADC data/control/source bitfields, comparator bitfields, calibration constants, `enum wm831x_auxadc`, and `wm831x_auxadc_read()` / `_read_uv()`.
- Dependencies/integration: depends on opaque `struct wm831x`; used by the WM831x core and any client wanting raw or microvolt-converted measurements.
- Risks: most register fields are raw 12-bit values; conversion correctness depends on calibration and source selection; comparator threshold programming is exposed as plain masks.
- Study notes: the enum values line up with source-select bits, making the ADC source mapping easy to follow.
