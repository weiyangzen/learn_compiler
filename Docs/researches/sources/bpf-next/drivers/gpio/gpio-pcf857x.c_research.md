# Research: sources/bpf-next/drivers/gpio/gpio-pcf857x.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-pcf857x.c`
Driver for quasi-bidirectional PCF/PCA/967x I2C expanders, where writing `1` turns a line into an input-like high state and writing `0` actively drives low. The important state is the software latch `out`, sampled `status`, optional `irq_enabled` bitmask, and 8-bit vs 16-bit I/O helpers; probe may use a reset GPIO or `lines-initial-states` to seed the latch, then optionally registers a threaded parent IRQ that compares successive samples and fans out nested GPIO IRQs. Integration is deliberately simple, but the hardware model is inherently ambiguous for direction/readback, and the IRQ path has a visible weakness: read errors in `pcf857x_irq()` are treated as a raw status value and can contaminate edge-detection logic.
