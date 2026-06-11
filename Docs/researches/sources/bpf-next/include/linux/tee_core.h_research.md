# Research: sources/bpf-next/include/linux/tee_core.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/tee_core.h`
- Purpose: generic TEE core API exposed to specific TEE drivers.
- Important symbols: shared-memory flags `TEE_SHM_*`; `struct tee_device`, `tee_driver_ops`, `tee_desc`, `tee_protmem_pool(_ops)`, `tee_shm_pool(_ops)`; lifecycle APIs for device registration, DMA heaps, context open/close, shared-memory allocation/lookup/refcounting, and client UUID calculation.
- Dependencies: device/cdev/idr/kref/scatterlist/dma-buf/UUID infrastructure plus public `tee.h` and client-facing `tee_drv.h`.
- Integration role: specific TEE implementations fill `tee_desc`/`tee_driver_ops`, allocate/register `tee_device`, and rely on common context/shm/bookkeeping provided here.
- Risks/study notes: multiple overlapping ownership domains exist (`tee_device`, `tee_context`, `tee_shm`), and comments explicitly warn about unregistration vs. lingering contexts; shared-memory kind is encoded by flags, so helpers like `tee_shm_is_dynamic()` are part of correctness, not just convenience.
