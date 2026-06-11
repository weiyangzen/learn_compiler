# Research: sources/bpf-next/drivers/media/rc/ite-cir.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/ite-cir.c`
- Purpose: full PnP RC-core driver for ITE CIR hardware, covering receive, transmit, suspend/resume, IRQ handling, and per-chip register programming for IT8704/8713/8708/8709 variants.
- Important symbols: module params `sample_period` and `model_number`; generic helpers `ite_decode_bytes()`, `ite_set_carrier_params()`, `ite_tx_ir()`, `ite_cir_isr()`; per-variant ops tables in `ite_dev_descs[]`; PnP entrypoints `ite_probe/remove/suspend/resume/shutdown`.
- Dependencies/integration: depends on Linux PnP, port I/O (`inb/outb`), IRQs, waitqueues, spinlocks, and `rc-core`; binds PnP IDs in `ite_ids[]`, allocates/registers `struct rc_dev`, and exposes raw IR RX plus TX through RC-core callbacks.
- Risks/study notes: TX path mixes locking, waitqueues, and interrupt-driven FIFO refill; `last_idx &= (ITE_TX_FIFO_LEN);` looks suspicious because ring wrap usually masks with `LEN - 1`; several model descriptors set `.disable_rx = it87_idle_rx`/similar instead of the stronger disable helper, so compare intended semantics carefully; IT8709 access is explicitly racy around SRAM FIFO reset and uses reverse-engineered bridge protocol.
