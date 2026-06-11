# Research: sources/bpf-next/drivers/input/touchscreen/wacom_i2c.c

Source group: `group-002037-3d93abffb902`
Grouped report: `Docs/researches/groups/group-002037-3d93abffb902_research.md`

## `sources/bpf-next/drivers/input/touchscreen/wacom_i2c.c`
- Purpose: I2C driver for Wacom Penabled EMR digitizers.
- Important symbols: `wacom_query_device()` issues a feature-report-style transfer to fetch max X/Y, max pressure, and firmware version; `wacom_i2c_irq()` parses tip/barrel/eraser/proximity bits plus X/Y/pressure and chooses `BTN_TOOL_PEN` vs `BTN_TOOL_RUBBER`.
- Dependencies: plain I2C transfers, threaded IRQs, input core.
- Integration role: probe queries device capabilities before allocating the input device, then registers pen keys and absolute axes and leaves IRQ disabled until `open()`.
- Risks/study notes: PM handlers unconditionally disable/enable the IRQ, so suspend/open ordering is worth checking; runtime data format is assumed to match the static 19-byte buffer layout used here.
