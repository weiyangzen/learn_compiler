# Research: sources/bpf-next/drivers/firmware/arm_scmi/shmem.c

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/shmem.c`
- Purpose: shared-memory transport helper implementing the SMT-like memory layout and common shmem operations used by mailbox/SMC/OP-TEE static-shmem transports.
- Important symbols: `struct scmi_shared_mem`, 32-bit aligned copy helpers, `shmem_tx_prepare()`, `shmem_fetch_response()`, `shmem_fetch_notification()`, `shmem_poll_done()`, `shmem_setup_iomap()`, and exported `scmi_shared_mem_operations_get()`.
- Dependencies/integration/risk/study notes: depends on DT `shmem` phandles, optional `reg-io-width`, and SCMI core transport abstractions. The most important behavior is waiting for channel-free before overwriting shared memory, then encoding interrupt/poll flags and packed SCMI header. Risk centers on permanent transport degradation after channel timeout, plus alignment assumptions when `reg-io-width=4`.
