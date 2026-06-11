# Research: sources/bpf-next/drivers/misc/mei/hw-txe.c

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/hw-txe.c`
Purpose: TXE/SeC transport backend implementing aliveness/readiness handshakes, fixed-size payload writes/reads, interrupt translation, reset/start logic, and TXE-specific `mei_hw_ops`.

Important symbols/configuration:
- Register accessors for SEC and bridge BARs: `mei_txe_sec_reg_*`, `mei_txe_br_reg_*`.
- Power/aliveness handling: `mei_txe_aliveness_set_sync()`, `mei_txe_aliveness_wait()`, `mei_txe_pg_state()`.
- Readiness helpers: `mei_txe_readiness_get()`, `mei_txe_readiness_wait()`.
- Transport I/O: `mei_txe_write()`, `mei_txe_read_hdr()`, `mei_txe_read()`.
- Interrupt path: `mei_txe_check_and_ack_intrs()`, `mei_txe_irq_quick_handler()`, `mei_txe_irq_thread_handler()`.
- Device init: `mei_txe_dev_init()`.

Dependencies:
- Uses generic core handlers `mei_irq_read_handler()`, `mei_irq_write_handler()`, HBM PG enums, and shared structures from `mei_dev.h`/`client.h`.
- Hardware constants come from `hw-txe-regs.h`.

Integration role:
- Alternate backend for TXE devices where transport semantics are message-RAM/doorbell based rather than ring-buffer based.

Risks:
- `mei_txe_write()` requires both aliveness asserted and input-ready state; otherwise writes fail with `-EAGAIN`.
- Interrupt state is manually flattened into `hw->intr_cause`; correctness depends on explicit ack ordering.
- Reset/startup assumes aliveness/readiness settle within short fixed timeouts.

Study notes:
- The key conceptual model is host/firmware readiness plus aliveness, then single-message payload exchange via doorbells.
- `TXE_HBUF_DEPTH` is synthetic and only mimics queue depth for the generic core.
