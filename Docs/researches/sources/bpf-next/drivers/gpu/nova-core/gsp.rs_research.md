# Research: sources/bpf-next/drivers/gpu/nova-core/gsp.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/gsp.rs`
- Purpose: defines persistent GSP runtime-side shared memory objects: libos init arguments, log buffers, command queue, and RM arguments.
- Important symbols: `GSP_PAGE_SHIFT/SIZE`, `LogBuffer`, `LogBuffers`, `Gsp`, `PteArray`, `RM_LOG_BUFFER_NUM_PAGES`, `Gsp::new`.
- Dependencies: coherent DMA allocation, debugfs scopes, command queue, generated fw argument types.
- Integration role: runtime state used after GSP is booted; its DMA handles are passed into Falcon mailboxes and later GSP RPC flows.
- Risks: `LogBuffer::new` writes internal PTE map into the same buffer that also stores queue metadata; layout assumptions are fixed. Debugfs setup relies on global `DEBUGFS_ROOT` lifetime invariants.
- Study notes: `libos` entries are named resources (`LOGINIT`, `LOGINTR`, `LOGRM`, `RMARGS`) consumed by GSP-RM during init.
