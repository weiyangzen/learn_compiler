# Research: sources/bpf-next/drivers/accel/habanalabs/common/memory_mgr.c

Source group: `group-000980-96df33fb4ebc`
Grouped report: `Docs/researches/groups/group-000980-96df33fb4ebc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/memory_mgr.c`
- Purpose: small unified manager for driver-owned mmap-able buffers, using handle allocation plus refcounted lifetime management.
- Important symbols/config: `hl_mmap_mem_buf_get/put/put_handle`, allocator `hl_mmap_mem_buf_alloc`, mmap path `hl_mem_mgr_mmap`, teardown `hl_mem_mgr_fini`, handle encoding `(((u64)rc | mem_id) << PAGE_SHIFT)`.
- Dependencies: `idr`, `kref`, per-buffer polymorphic callbacks in `hl_mmap_mem_buf_behavior`, and VMA close handling through `hl_mmap_mem_buf_vm_close`.
- Integration role: used by higher-level features such as timestamp buffers and likely command buffers to expose kernel-managed objects to userspace through stable handles and one-shot mmap.
- Risks: teardown is best-effort if buffers are still referenced; `hl_mem_mgr_fini()` logs busy objects and leaves final destruction to later refcount drops. `hl_mem_mgr_mmap()` enforces single active mmap via `atomic_cmpxchg(&buf->mmap, 0, 1)`.
- Study notes: this is infrastructure, not policy. Research any concrete buffer type by finding its `hl_mmap_mem_buf_behavior` instance and then coming back here for common lifetime rules.
