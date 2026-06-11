# Research: sources/bpf-next/arch/s390/mm/cmm.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/mm/cmm.c`
- Purpose: implements the s390 Collaborative Memory Management (CMM) interface for cooperative page surrender/reuse, including optional IUCV/SMSG control.
- Important symbols: page-tracking lists via `struct cmm_page_array`; global targets/counters (`cmm_pages*`, `cmm_timed_pages*`); worker thread `cmm_thread`; page donation/reclaim helpers (`cmm_alloc_pages`, `cmm_free_pages`); timeout timer; OOM notifier; sysctl handlers for `cmm_pages`, `cmm_timed_pages`, `cmm_timeout`; optional `cmm_smsg_target()` for SMSG commands.
- Dependencies: page allocation/freeing, `diag10_range()` to hand pages to the hypervisor, kthread/timer/sysctl/OOM-notifier infrastructure, and optional `drivers/s390/net/smsgiucv.h` when `CONFIG_CMM_IUCV` is enabled.
- Integration role: acts as a guest-side balloon-like mechanism controlled locally via sysctl/module params or remotely via SMSG, with both persistent and timed page surrender.
- Risks: uses global mutable state and linked lists of surrendered pages; mis-sizing or message misuse can starve the guest. Timed reclaim and OOM reclaim interact through shared targets and a background thread, so state transitions are nontrivial.
- Study notes: the key lifecycle is “allocate page -> `diag10_range` donate -> remember address in page-array list -> later free back normally.” The timed-page path is just the same mechanism with a decay timer on the target count.
