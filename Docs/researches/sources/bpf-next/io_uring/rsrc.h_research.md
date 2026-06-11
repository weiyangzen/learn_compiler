# Research: sources/bpf-next/io_uring/rsrc.h

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/rsrc.h`
- Purpose: resource-layer types and APIs for registered files/buffers.
- Important symbols: `struct io_rsrc_node`, `struct io_mapped_ubuf`, `struct io_imu_folio_data`, `IORING_RSRC_FILE`, `IORING_RSRC_BUFFER`, lookup/reset/put inlines, import helpers, registration helpers, and vector helpers.
- Dependencies/integration: shared by open/close, splice, rw, uring_cmd, and register paths.
- Risks/study notes: `io_put_rsrc_node()` and `io_reset_rsrc_node()` require `ctx->uring_lock`; that locking requirement is critical because node refs are plain integers, not atomic/refcount_t.
