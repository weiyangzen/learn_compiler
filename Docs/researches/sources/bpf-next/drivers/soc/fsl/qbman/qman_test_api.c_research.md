# Research: sources/bpf-next/drivers/soc/fsl/qbman/qman_test_api.c

Source group: `group-003287-407598e20dca`
Grouped report: `Docs/researches/groups/group-003287-407598e20dca_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/qman_test_api.c`
- Functional API test for frame-queue lifecycle and enqueue/dequeue behavior: creates a local FQ, initializes it parked, tests volatile dequeue in full and partial modes, schedules normal dequeue, retires/OOSes the FQ, and validates dequeued frame descriptors against an incrementing synthetic pattern.
- Important symbols/config are `FQ_FLAGS`, `NUM_ENQUEUES`, `NUM_PARTIAL`, `VDQCR_FLAGS`, callbacks `cb_dqrr`/`cb_ern`/`cb_fqs`, and descriptor helpers `fd_init`, `fd_inc`, `fd_neq`. The test uses a single static `qman_fq` with callback wiring and a waitqueue for completion.
- Depends on the exported QMan API from `qman.c` plus `qm_fd_*` helpers/macros. Integration role is regression coverage for common SW-facing FQ operations and MR/DQRR callback paths.
- Risks/study notes: uses global static state (`fd`, `fd_dq`, completion flags), so it is not re-entrant or parallel-safe. `cb_ern()` is explicitly unimplemented and treats any ERN as a test failure.
