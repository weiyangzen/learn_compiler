# Research: sources/bpf-next/drivers/net/ethernet/cavium/common/cavium_ptp.c

Source group: `group-002423-1d8a899681d0`
Grouped report: `Docs/researches/groups/group-002423-1d8a899681d0_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/common/cavium_ptp.c`
- Purpose: PCI driver for Cavium hardware PTP clock, exporting a shared clock service to other drivers.
- Important symbols: device IDs for PTP/RST devices, register offsets (`PTP_CLOCK_*`, `RST_BOOT`), `ptp_cavium_clock_get()`, exported `cavium_ptp_get/put()`, and the `ptp_clock_info` callbacks `adjfine/adjtime/gettime/settime/enable`.
- Dependencies: PCI core, PTP kernel API, `cyclecounter`/`timecounter`, 64-bit MMIO (`readq/writeq`), and the companion header `cavium_ptp.h`.
- Integration role: probes the PTP coprocessor, enables hardware timekeeping, computes compensation from the reset block’s boot multiplier, registers a Linux PTP clock, and lets network drivers translate device timestamps with shared timecounter state.
- Risks: probe intentionally returns success even on initialization failure and stores `ERR_PTR(err)` in driver data so `cavium_ptp_get()` can distinguish “failed probe” from “not yet probed”; this is subtle and easy to misuse. Clock-rate discovery falls back to `CLOCK_BASE_RATE * 16` if the reset device is missing. `adjfine()` depends on fixed-point arithmetic staying in range.
- Study notes: understand `timecounter` usage first; then follow `cavium_ptp_probe()` and see how exported getters hand a refcounted `pci_dev`-backed service to other modules.
