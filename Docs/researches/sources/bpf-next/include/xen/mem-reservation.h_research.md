# Research: sources/bpf-next/include/xen/mem-reservation.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/mem-reservation.h`
- Purpose: Linux-side helpers for Xen memory reservation operations and page scrubbing.
- Important symbols: global `xen_scrub_pages`, inline `xenmem_reservation_scrub_page()`, conditional PVMMU mapping update/reset wrappers, and exported reservation ops `xenmem_reservation_increase/decrease`.
- Dependencies/integration: depends on Linux page/highmem APIs and `xen/page.h`; wrappers call arch/PV implementations only when `CONFIG_XEN_HAVE_PVMMU` and `xen_pv_domain()` are true.
- Risks: behavior is config- and runtime-gated, so non-PV paths silently no-op. Scrubbing depends on `xen_scrub_pages`, which affects security/performance tradeoff.
- Study notes: this is not public Xen ABI; it is Linux glue over Xen memory reservation flows.
