# Research: sources/bpf-next/drivers/i2c/busses/i2c-ocores.c

Source group: `group-001912-0a9284e75dfa`
Grouped report: `Docs/researches/groups/group-001912-0a9284e75dfa_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-ocores.c`
- Purpose: generic OpenCores/GRLIB I2C master driver with both IRQ and polling/atomic transfer paths. `struct ocores_i2c` tracks current message cursor and register-access variant.
- Key symbols/config: pluggable register accessors for 8/16/32-bit LE/BE and GRLIB merged-prescaler layout, transfer state machine in `ocores_process()`, timeout fallback via `ocores_process_timeout()`, and polling path `ocores_process_polling()`. DT knobs include `reg-shift`, deprecated `regstep`, `reg-io-width`, `clock-frequency`, and `opencores,ip-clock-frequency`.
- Dependencies/integration/risk: integrates as a platform driver with optional IRQ, optional clk, OF matching, and `xfer_atomic`. Risk points are the global `ocores_algorithm.xfer` mutation during probe, broken-IRQ compatibility path for SiFive FU540, and prescaler validation that rejects >10% clock mismatch.
