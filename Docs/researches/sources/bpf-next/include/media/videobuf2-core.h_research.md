# Research: sources/bpf-next/include/media/videobuf2-core.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/media/videobuf2-core.h`
- Purpose: core videobuf2 framework header defining queue, buffer, plane, memory-allocator, and driver callback contracts for streaming I/O.
- Important symbols: `enum vb2_memory`, `enum vb2_buffer_state`, `struct vb2_mem_ops`, `struct vb2_ops`, `struct vb2_buf_ops`, `struct vb2_buffer`, `struct vb2_plane`, `struct vb2_queue`, and the `vb2_core_*` API surface.
- Configuration/ABI details: buffer counts/plane counts are hard-limited by `VB2_MAX_FRAME` and `VB2_MAX_PLANES`; several debug counters appear only under `CONFIG_VIDEO_ADV_DEBUG`.
- Integration role: subsystem-neutral base used by V4L2/DVB wrappers. Drivers provide `vb2_ops` and allocator `vb2_mem_ops`; vb2 core owns queue state, buffer lifetime, DMA sync sequencing, and request integration.
- Risks: callback contracts are strict. `start_streaming()` must return all pre-queued buffers on failure; `stop_streaming()` must return every driver-owned buffer; MMAP/USERPTR/DMABUF allocators have different required ops; request vs direct-qbuf usage is mutually exclusive per queue session.
- Study notes: the lifecycle is `queue_init -> reqbufs/create_bufs -> prepare/qbuf -> streamon -> done/dqbuf -> streamoff/release`. The inline helpers at the end are worth reading because they encode many invariants used throughout drivers.
