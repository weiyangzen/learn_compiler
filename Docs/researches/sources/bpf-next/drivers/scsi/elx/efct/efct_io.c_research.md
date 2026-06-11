# Research: sources/bpf-next/drivers/scsi/elx/efct/efct_io.c

Source group: `group-003196-b74fead65498`
Grouped report: `Docs/researches/groups/group-003196-b74fead65498_research.md`

## `sources/bpf-next/drivers/scsi/elx/efct/efct_io.c`
Purpose: allocates and recycles higher-level `struct efct_io` objects, separate from low-level `struct efct_hw_io`, and supports lookup of active target IOs by FC exchange IDs.

Important symbols/configuration:
- `struct efct_io_pool`: fixed pool of `EFCT_NUM_SCSI_IOS` pointers plus freelist and lock.
- `efct_io_pool_create()` allocates each `efct_io`, per-IO response DMA buffer, and software SGL array.
- `efct_io_pool_io_alloc()` resets most request-visible state and bumps xport allocation counters.
- `efct_io_pool_io_free()` returns object to freelist and frees associated HW IO if present.
- `efct_io_find_tgt_io()` walks a node’s `active_ios` to find a matching target command by `ox_id`/`rx_id`.

Dependencies:
- Uses `efct_hw_io_free()` for hardware cleanup.
- Depends on `struct efct_io` from `efct_io.h` and node/xport structures defined elsewhere.

Integration role:
- Sits between protocol-layer command objects and finite hardware XRIs. Higher layers allocate `efct_io`; dispatch code later binds an `efct_hw_io`.

Risks:
- `efct_io_pool_free()` frees SGL/response DMA but does not `kfree(io)` for each object visible in this file; either intentional elsewhere or a leak.
- Fixed pool size `8192` may be high in memory footprint and static even if hardware `n_io` is lower.
- Freelist operations are safe, but per-IO lifetime also depends on node list/refcount correctness outside this file.

Study notes:
- Distinguish pool allocation from active command lifetime: pool owns memory, refcounts govern in-flight use.
- `efct_io_find_tgt_io()` is central to ABTS/TMF lookup.
