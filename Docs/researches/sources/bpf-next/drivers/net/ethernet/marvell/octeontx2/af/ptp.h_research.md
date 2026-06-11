# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/ptp.h

Source group: `group-002536-3af5a3582ba9`
Grouped report: `Docs/researches/groups/group-002536-3af5a3582ba9_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/ptp.h`
- Purpose: minimal AF-visible PTP interface and state container.
- Important symbols/configuration: `struct ptp` holds the owning `pci_dev`, BAR mapping, a silicon-specific timestamp read callback, `spinlock_t ptp_lock`, errata `hrtimer` state, and derived clock parameters (`clock_rate`, `clock_period`).
- Dependencies/integration: included by both `ptp.c` and AF code (`rvu.h`/`rvu.c`); exports `ptp_get()`, `ptp_put()`, `ptp_start()`, and the external `ptp_driver`.
- Risks: header intentionally exposes only a narrow lifecycle API; any new user that bypasses `ptp_get()`/`ptp_put()` would break probe ordering and PCI refcount assumptions.
- Study notes: the callback field `read_ptp_tstmp` is the main abstraction for silicon-dependent clock reads.
