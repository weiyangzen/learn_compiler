# Research: sources/bpf-next/drivers/net/ethernet/cavium/common/cavium_ptp.h

Source group: `group-002423-1d8a899681d0`
Grouped report: `Docs/researches/groups/group-002423-1d8a899681d0_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/common/cavium_ptp.h`
- Purpose: shared API and state definition for the Cavium PTP clock service.
- Important symbols: `struct cavium_ptp` with PCI device, spinlock, cycle/time counters, MMIO base, clock rate, and registered `ptp_clock`; inline helpers `cavium_ptp_tstamp2time()` and `cavium_ptp_clock_index()`.
- Dependencies: `ptp_clock_kernel.h`, `timecounter.h`, and `CONFIG_CAVIUM_PTP` reachability.
- Integration role: gives other drivers a small, lock-safe interface for borrowing the shared PTP service without hard-linking to implementation details.
- Risks: consumers must pair `cavium_ptp_get()`/`cavium_ptp_put()` correctly; stubbed-out non-PTP versions silently return `ERR_PTR(-ENODEV)`, `0`, or `-1`, so callers must handle disabled-config cases explicitly.
- Study notes: the `IS_REACHABLE()` split is important when a NIC driver can be built-in or modular independently of the PTP module.
