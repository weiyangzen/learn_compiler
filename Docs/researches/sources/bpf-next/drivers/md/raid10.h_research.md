# Research: sources/bpf-next/drivers/md/raid10.h

Source group: `group-002096-5a168fcfb524`
Grouped report: `Docs/researches/groups/group-002096-5a168fcfb524_research.md`

## `sources/bpf-next/drivers/md/raid10.h`
- Purpose: private data structures and state definitions for the RAID10 personality.
- `struct raid10_info` models one mirror slot with `rdev`, optional `replacement`, and `head_position` used by read balancing.
- `struct r10conf` is the main array context: geometry (`prev` and `geo`), reshape progress/safety, retry and pending-write queues, barrier/resync synchronization, mempools (`r10bio_pool`, `r10buf_pool`), temporary page, split bioset, md thread pointer, and cluster resync window bounds.
- `struct geom` captures layout-decoded geometry; the presence of both `prev` and `geo` shows reshape must support two mappings concurrently.
- `struct r10bio` is the per-request/per-background-operation carrier. It multiplexes normal I/O, resync, recovery, reshape, and discard via `state`, `remaining`, `master_bio`, `read_slot`, and the flexible `devs[]` array.
- `struct r10dev` uses a union where the second member is either `repl_bio` or an `rdev` pointer, depending on request type; callers must respect `read_slot`/state to interpret it correctly.
- Important state flags in `enum r10bio_state`: success/failure (`R10BIO_Uptodate`, `R10BIO_ReadError`, `R10BIO_WriteError`), operation type (`IsSync`, `IsRecover`, `IsReshape`, `Discard`), reshape mapping (`Previous`), and optimization/error-repair markers (`MadeGood`, `FailFast`, `Returned`).
- Dependencies/integration: this header assumes md core types (`mddev`, `md_rdev`, `md_thread`), block-layer bios/pages, and Linux synchronization primitives. It is tightly coupled to `raid10.c`.
- Risks/study notes: the header comment on `raid10_info.rdev` is important; `rdev` can become `NULL` asynchronously, so safe access rules are part of the ABI for the implementation. Most bugs here would be lifetime/ownership mistakes rather than pure layout errors.
