# Research: sources/bpf-next/drivers/firmware/samsung/exynos-acpm.c

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/samsung/exynos-acpm.c`
- Purpose: main Samsung Exynos ACPM mailbox protocol driver, handling shared-memory queue discovery, request/response sequencing, and consumer handle export.
- Important symbols: shared-memory descriptors `struct acpm_shmem` / `acpm_chan_shmem`, runtime structures `acpm_chan`, `acpm_info`, sequence handling bitmap `bitmap_seqnum`, transport `acpm_do_xfer()`, consumer getter `devm_acpm_get_by_node()`, probe `acpm_probe()`.
- Dependencies/integration: depends on SRAM/shared memory described by DT `shmem`, Exynos mailbox API, platform child population, and the helper layers for DVFS/PMIC ops. Also registers a platform device for ACPM clocks named from match data.
- Behavior: probe maps SRAM, reads channel metadata from a fixed/initdata offset, requests mailbox channels, allocates per-seqnum RX staging buffers, and exposes function pointers via `acpm->handle.ops`. Runtime TX assigns unique 6-bit sequence numbers and polls RX queues until the matching response is drained or timed out.
- Risks: only polling completion is supported; interrupt-mode channels return `-EOPNOTSUPP`. Queue management is subtle: sequence reuse, RX draining, and saved out-of-order responses all depend on correct firmware semantics. `mbox_request_channel(cl, 0)` is used for every ACPM channel instance, so mailbox side indexing assumptions are external.
- Study notes: the queue model is the heart of the file. Read `acpm_prepare_xfer()`, `acpm_get_rx()`, and `acpm_wait_for_queue_slots()` together.
