# Research: sources/bpf-next/drivers/regulator/wm831x-dcdc.c

Source group: `group-003134-906e63c46c7f`
Grouped report: `Docs/researches/groups/group-003134-906e63c46c7f_research.md`

## `sources/bpf-next/drivers/regulator/wm831x-dcdc.c`
- Purpose: multi-driver implementation for WM831x buck converters (`buckv`, `buckp`), boost converters, and “external power enable” rails, including DVS GPIO support and fault IRQ notification.
- Key symbols/config: `struct wm831x_dcdc` carries descriptor state plus DVS-related cached selectors and optional GPIO; `wm831x_buckv_ops` handles linear-range voltage control, current limits, suspend voltage/mode, and DVS switching; separate platform drivers are registered for `wm831x-buckv`, `wm831x-buckp`, `wm831x-boostp`, and `wm831x-epe`.
- Integration, risks, study notes: depends on WM831x MFD regmap/IRQ helpers, per-subdevice IORESOURCE_REG regions, optional platform data for DVS and init data, and named IRQs (`UV`, `HC`); visible bug risk: `wm831x_boostp_probe()` and `wm831x_epe_probe()` compute `ARRAY_SIZE(pdata->...)` before checking `pdata` for NULL, so missing platform data can crash early.
