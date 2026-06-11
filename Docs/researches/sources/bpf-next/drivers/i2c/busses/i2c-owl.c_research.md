# Research: sources/bpf-next/drivers/i2c/busses/i2c-owl.c

Source group: `group-001912-0a9284e75dfa`
Grouped report: `Docs/researches/groups/group-001912-0a9284e75dfa_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-owl.c`
- Purpose: Actions Semi Owl SoC I2C master driver with FIFO-based transfers, interrupt and atomic/polling modes, and limited combined write-then-read support.
- Key symbols/config: controller reset/FIFO reset, clock divider setup in `owl_i2c_set_freq()`, transfer worker `owl_i2c_xfer_common()`, IRQ-side FIFO draining/filling in `owl_i2c_xfer_data()`, and adapter quirks capping lengths and combined-message form.
- Dependencies/integration/risk: uses platform resources, clk, OF `clock-frequency`, and an interrupt completion model guarded by a spinlock. Risks include ambiguous FIFO status naming/semantics, manual repeated-start command construction, timeout/stop recovery on failure, and support limited to 100 kHz or 400 kHz only.
