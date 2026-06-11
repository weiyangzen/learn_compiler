# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/uapi.c

Source group: `group-001975-0425eb50db3b`
Grouped report: `Docs/researches/groups/group-001975-0425eb50db3b_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/uapi.c`
Implements Broadcom-specific RDMA uverbs methods and object registration for userspace interaction with `bnxt_re`, mainly around mmap-able pages, toggle memory, and doorbell regions.

Important symbols/configuration:
- Lookup helpers: `bnxt_re_search_for_cq()` and `bnxt_re_search_for_srq()` scan `rdev->cq_hash`/`srq_hash` by hardware ID.
- Uverbs handlers:
  - `BNXT_RE_METHOD_NOTIFY_DRV` triggers `bnxt_re_pacing_alert()`.
  - `BNXT_RE_METHOD_ALLOC_PAGE` exposes WC doorbell or pacing DBR pages via mmap entries.
  - `BNXT_RE_METHOD_GET_TOGGLE_MEM` exposes CQ/SRQ toggle pages.
  - `BNXT_RE_METHOD_DBR_ALLOC` allocates a user-context DPI and maps its UC doorbell page.
  - `BNXT_RE_METHOD_GET_DEFAULT_DBR` returns the context’s default doorbell region.
- Cleanup paths: `alloc_page_obj_cleanup()`, `get_toggle_mem_obj_cleanup()`, `bnxt_re_dbr_cleanup()`.
- Export table: `bnxt_re_uapi_defs[]`.

Dependencies and integration role:
- Built on RDMA core uverbs infrastructure: `uverbs_attr_*`, `DECLARE_UVERBS_*`, `ib_uverbs_get_ucontext()`.
- Uses Broadcom ABI/types from `<rdma/bnxt_re-abi.h>` plus internal qplib/device headers.
- Bridges userspace ioctls to kernel-managed mmap entries and DPI allocation/freeing.

Risks:
- `BNXT_RE_METHOD_ALLOC_PAGE` copies `dpi` back to userspace for all cases, but `dpi` is only assigned in the `BNXT_RE_ALLOC_WC_PAGE` branch. For `BNXT_RE_ALLOC_DBR_BAR_PAGE` and `BNXT_RE_ALLOC_DBR_PAGE`, it is left uninitialized.
- CQ/SRQ hash lookups show no visible locking/ref protection here; safety depends on external lifetime rules not shown in this prompt.
- Toggle-memory mapping trusts resource IDs to locate `uctx_*_page` backing addresses; teardown ordering must stay correct.

Study notes:
- The file is mostly declarative once the handlers are understood; the `DECLARE_UVERBS_*` blocks are the effective API schema.
- Object-backed methods (`ALLOC_PAGE`, `GET_TOGGLE_MEM`, `DBR`) all follow the same pattern: allocate/find resource, create mmap entry, finalize uobject, return offsets.
