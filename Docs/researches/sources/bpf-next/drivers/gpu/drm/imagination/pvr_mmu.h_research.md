# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_mmu.h

Source group: `group-001698-a0a011bfa226`
Grouped report: `Docs/researches/groups/group-001698-a0a011bfa226_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_mmu.h`
Purpose: public MMU header exposing page-size/address-space constants and opaque context APIs for VM mapping code.

Important symbols/configuration:
- `PVR_DEVICE_PAGE_SIZE`, `PVR_DEVICE_PAGE_SHIFT`, `PVR_DEVICE_PAGE_MASK` are hard-wired to host `PAGE_SIZE/PAGE_SHIFT/PAGE_MASK`.
- Address-space constants are fixed to `SZ_1T` with `PVR_PAGE_TABLE_ADDR_BITS` and `PVR_PAGE_TABLE_ADDR_MASK`.
- Exposed APIs cover MMU cache flush (`pvr_mmu_flush_request_all`, `pvr_mmu_flush_exec`), MMU context lifecycle, op-context lifecycle, and map/unmap entry points.

Dependencies:
- Opaque `struct pvr_device`, `struct pvr_mmu_context`, `struct pvr_mmu_op_context`, `struct sg_table`.
- Consumers are expected to come from VM/context code, not manipulate page tables directly.

Integration role:
- Defines the interface boundary between VM code and MMU implementation.
- Encodes assumptions that must match device features checked elsewhere, especially page size and 1TB VA space.

Risks:
- Page size is not runtime-selectable; any platform with unsupported CPU page size is compile-time rejected.
- The fixed `SZ_1T` VA-space contract means firmware/device feature mismatch is a hard integration point.

Study notes:
- This header is intentionally narrow: callers see contexts and mapping APIs, not page-table internals.
- The constants here directly shape the layout logic in `pvr_mmu.c`.
