# Research: sources/bpf-next/drivers/input/touchscreen/egalax_ts.c

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/egalax_ts.c`
- Purpose: I2C multitouch driver for EETI eGalax controllers in report mode `0x04`.
- Important symbols: `egalax_ts_interrupt()` reads one 10-byte packet, rejects mouse/vendor modes, decodes slot id/valid/down bits, and reports MT position plus pressure; `egalax_wake_up_device()` toggles a `"wakeup"` GPIO to generate the falling edge the controller expects.
- Configuration/dependencies: depends on I2C, MT slots, optional wakeup GPIO, and PM commands; suspend sends a hard-coded vendor suspend packet unless wakeup is used.
- Integration role: probe wakes the controller, sends a firmware-version request (but does not parse a reply here), sets up MT-capable input ranges, and attaches a threaded IRQ.
- Risks/study notes: driver ignores packets outside multitouch mode entirely; no explicit checksum or packet-length validation beyond `i2c_master_recv()` success; wakeup GPIO is requested transiently inside the wake helper rather than stored.
