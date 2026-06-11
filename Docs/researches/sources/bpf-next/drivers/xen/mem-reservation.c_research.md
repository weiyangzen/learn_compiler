# Research: sources/bpf-next/drivers/xen/mem-reservation.c

Source group: `group-003519-4a06e1c11b58`
Grouped report: `Docs/researches/groups/group-003519-4a06e1c11b58_research.md`

## `sources/bpf-next/drivers/xen/mem-reservation.c`
Purpose: thin helpers around Xen memory reservation hypercalls plus PV VA/P2M remapping helpers for pages whose machine assignment changes.

Important symbols/configuration:
- Global `xen_scrub_pages` core param controls page scrubbing policy default.
- `xenmem_reservation_increase()` wraps `XENMEM_populate_physmap`; `xenmem_reservation_decrease()` wraps `XENMEM_decrease_reservation`.
- Under `CONFIG_XEN_HAVE_PVMMU`, `__xenmem_reservation_va_mapping_update/reset()` rewrites VA mappings and phys-to-machine entries page-by-page.

Dependencies:
- Xen memory hypercalls and Xen PFN/page-granularity conventions.
- PV MMU support and `HYPERVISOR_update_va_mapping`.

Integration role:
- Used by grant-table DMA allocation code to hand pages out of and back into Xen reservations while preserving guest mappings.

Risks:
- Assumes Xen and Linux page granularity match in PV MMU helpers (`BUILD_BUG_ON`).
- Reservation APIs require different frame-number semantics: increase takes Xen-PFN-based PFNs, decrease takes GFNs.

Study notes:
- Small file; main thing to remember is that “increase” and “decrease” expect different address-space interpretations.
