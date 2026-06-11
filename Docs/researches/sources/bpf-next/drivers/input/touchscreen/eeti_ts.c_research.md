# Research: sources/bpf-next/drivers/input/touchscreen/eeti_ts.c

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/eeti_ts.c`
- Purpose: small I2C driver for EETI panels using fixed 6-byte motion packets and optional attention GPIO.
- Important symbols: `eeti_ts_report_event()` decodes variable resolution from report bits and reports optional pressure; `eeti_ts_isr()` loops while `attn_gpio` indicates queued data; open/close only start and stop IRQ processing.
- Configuration/dependencies: depends on I2C, optional `attn` GPIO, touchscreen property parsing, and PM wake handling; compatible `"eeti,exc3000-i2c"` is exposed here even though protocol is distinct from `exc3000.c`.
- Integration role: probe does almost no hardware probing, registers a threaded IRQ, disables the device until the input node is opened, and uses suspend/resume to stop/start collection around wake capability.
- Risks/study notes: comments acknowledge the device is effectively unprobeable over I2C; without `attn_gpio`, driver assumes level-triggered IRQ reassertion for backlog draining.
