# Research: sources/bpf-next/drivers/crypto/amlogic/amlogic-gxl-core.c

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/amlogic/amlogic-gxl-core.c`
Purpose: platform driver and engine registration layer for the GXL crypto block. Important symbols: `meson_irq_handler()` matches one IRQ per flow, checks/completes the corresponding channel, and clears status; `mc_algs` exposes only AES `cbc(aes)` and `ecb(aes)` skciphers; `meson_allocate_chanlist()` allocates per-flow crypto engines and coherent descriptor tables; `meson_crypto_probe()` sets up MMIO, clock, per-flow IRQs, channel memory, algorithm registration, and optional debugfs. Dependencies/integration: depends on `crypto_engine`, the descriptor/rctx types in `amlogic-gxl.h`, and the cipher implementation in `amlogic-gxl-cipher.c`. Risks/study notes: `mc_algs` is mutable global state shared across devices; there is no runtime PM/reset management here, only bus clock enable/disable; interrupt handling assumes one IRQ per flow and treats unexpected IRQ/state combinations as logged errors rather than hard faults.
