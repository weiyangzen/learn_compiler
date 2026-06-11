# Research: sources/bpf-next/drivers/media/pci/cx88/cx88-input.c

Source group: `group-002163-4840cc842886`
Grouped report: `Docs/researches/groups/group-002163-4840cc842886_research.md`

## `sources/bpf-next/drivers/media/pci/cx88/cx88-input.c`
Purpose: handles cx88 remote-control input for both GPIO-polled remotes and sampled raw IR, plus optional IR receivers discovered on the cx88 I2C bus.

Important symbols/configuration: `struct cx88_IR`; module params `ir_samplerate`, `ir_debug`; key path `cx88_ir_handle_key()`; timer callback `cx88_ir_work()`; lifecycle `cx88_ir_init/start/stop/fini`; IRQ sample decoder `cx88_ir_irq()`; I2C-side attach helper `cx88_i2c_init_ir()`; board-specific `switch (core->boardnr)` tables for masks, polling intervals, keymaps, protocols.

Dependencies: `rc-core`, hrtimer, cx88 register access, `IR_i2c` helpers, I2C probing APIs. Uses `MO_GP{0,1,2}_IO`, `MO_DDS_IO`, `MO_SAMPLE_IO`, `PCI_INT_IR_SMPINT`.

Integration role: attaches an `rc_dev` to the cx88 core, translates raw GPIO patterns or sampled pulse/space runs into rc-core events, and instantiates `ir_video`/Hauppauge-compatible I2C IR devices when present.

Risks: heavy board-specific GPIO decoding and magic masks make regressions easy on new board IDs; polling intervals vary down to 1 ms and may be CPU-expensive; `cx88_i2c_init_ir()` resets `core->init_data` inside the probe loop, so only per-address special cases survive each iteration.

Study notes: there are two IR paths: raw sampled hardware (`ir->sampling`) and polled scancode GPIO (`ir->polling`). Special handling exists for NECX partial scancodes and multi-register GPIO encodings.
