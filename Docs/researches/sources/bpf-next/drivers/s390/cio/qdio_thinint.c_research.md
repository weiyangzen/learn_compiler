# Research: sources/bpf-next/drivers/s390/cio/qdio_thinint.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/qdio_thinint.c`
- Purpose: thin-interrupt support for QDIO, including indicator allocation, adapter interrupt registration, and dispatch to active QDIO devices.
- Important symbols: `qdio_establish_thinint`, `qdio_shutdown_thinint`, `test_nonshared_ind`, `tiqdio_thinint_handler`, `set_subchannel_ind`.
- Dependencies: adapter interrupt (`airq`) framework, CHSC SADC, RCU list management, indicator pool, and QDIO runtime helpers.
- Integration role: optional interrupt-delivery path used by supported QDIO devices instead of relying only on classic I/O interrupt handling.
- Risks: shared vs non-shared indicator behavior matters for lost-work avoidance; shutdown uses RCU deletion plus explicit indicator reset. `test_nonshared_ind()` is a fast-path correctness helper for polling restart.
- Study notes: only 63 devices get private indicators; the 64th slot is shared across the remainder.
