# Research: sources/bpf-next/include/linux/page_reporting.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/page_reporting.h`
- Free-page reporting device interface, typically for hypervisor/guest memory hinting.
- Important symbols/config: `PAGE_REPORTING_CAPACITY`, `PAGE_REPORTING_ORDER_UNSPECIFIED`, `struct page_reporting_dev_info`, and register/unregister APIs.
- Dependencies/integration: uses `scatterlist`, delayed work, zones/pages, and a device-provided `report()` callback to mark pages as “reported”.
- Risks/study notes: `PAGE_REPORTING_CAPACITY` must stay power-of-two per comment, implying algorithmic assumptions elsewhere. The header exposes state and callback contract but not locking/worker policy; those must be studied in implementation.
