# Research: sources/bpf-next/drivers/input/rmi4/rmi_f21.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_f21.c`
- Purpose: RMI Function 21 forcepad/click reporting driver. It reports one logical button, defaulting to `BTN_LEFT`.
- Important symbols: `struct f21_data` stores offsets/sizes for attention payload vs data register reads; `rmi_f21_attention()` extracts the force-click bit; `rmi_f21_probe()` derives report layout.
- Dependencies: shared input device from `rmi_driver_data`, generic RMI IRQ/config infrastructure, `input_report_key()`.
- Integration role: adds buttonpad semantics to the RMI input device and adapts to two report formats.
- Risks: visible code appears to parse `sensor_count`, `FINGER_COUNT_PRESENT`, and `NEW_REPORT_FORMAT` from `fn->fd.query_base_addr` bits instead of reading a query register, which is likely incorrect and would corrupt layout calculations; only one button is exposed.
- Study notes: the layout math is simple once the query source is trusted; verify whether `query_base_addr` use is intentional or a regression.
