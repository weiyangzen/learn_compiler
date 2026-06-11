# Research: sources/bpf-next/include/uapi/linux/dma-buf.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/dma-buf.h`
- Exposes DMA-BUF sharing ioctls: `dma_buf_sync` for CPU cache-coherency bracketing, `dma_buf_export_sync_file` and `dma_buf_import_sync_file` for explicit fence interop, plus `DMA_BUF_SET_NAME*` naming ioctls and flag constants like `DMA_BUF_SYNC_READ/WRITE/START/END`.
- This header integrates shared-memory pipelines across drivers/subsystems; the main study point is that `SYNC` only handles CPU coherency, not mutual exclusion with devices, and the ABI carries an Android compatibility quirk where 32/64-bit `SET_NAME` variants differ only by ioctl number.
