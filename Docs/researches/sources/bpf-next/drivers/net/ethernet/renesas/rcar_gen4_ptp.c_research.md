# Research: sources/bpf-next/drivers/net/ethernet/renesas/rcar_gen4_ptp.c

Source group: `group-002632-43f18eb6d292`
Grouped report: `Docs/researches/groups/group-002632-43f18eb6d292_research.md`

## `sources/bpf-next/drivers/net/ethernet/renesas/rcar_gen4_ptp.c`
- Purpose: standalone Renesas R-Car Gen4 gPTP clock driver exported for reuse by other drivers.
- Important symbols: private state `struct rcar_gen4_ptp_private`; PTP ops `rcar_gen4_ptp_adjfine()`, `rcar_gen4_ptp_adjtime()`, `rcar_gen4_ptp_gettime()`, `rcar_gen4_ptp_settime()`, `rcar_gen4_ptp_enable()`; helper `rcar_gen4_ptp_rate_to_increment()`; exported lifecycle/API `rcar_gen4_ptp_alloc()`, `rcar_gen4_ptp_register()`, `rcar_gen4_ptp_unregister()`, `rcar_gen4_ptp_clock_index()`, `rcar_gen4_ptp_gettime64()`.
- Dependencies/configuration: uses a dedicated register block and Linux PTP core; no ext-ts/per-out support is implemented (`enable` returns `-EOPNOTSUPP`).
- Integration role: supplies a reusable PHC abstraction for Gen4-capable Ethernet blocks such as the Renesas switch stack.
- Risks/study notes: time registers are split across several MMIO locations, so the lock is the only serialization for consistent snapshots/updates. The driver guards double registration with `initialized`, but otherwise assumes the caller owns resource lifetime and MMIO mapping validity.
