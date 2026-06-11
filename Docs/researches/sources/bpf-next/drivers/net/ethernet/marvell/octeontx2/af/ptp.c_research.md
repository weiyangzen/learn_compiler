# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/ptp.c

Source group: `group-002536-3af5a3582ba9`
Grouped report: `Docs/researches/groups/group-002536-3af5a3582ba9_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/ptp.c`
- Purpose: PCI-backed AF-side PTP block driver for Marvell OcteonTX2/CN10K. It probes the standalone PTP function, exposes clock operations to the AF via `struct ptp`, and services mailbox requests (`rvu_mbox_handler_ptp_op`, `rvu_mbox_handler_ptp_get_cap`) from net/MAC consumers.
- Important symbols/configuration: large CSR map for `PTP_CLOCK_CFG`, `PTP_CLOCK_*`, PPS threshold/increment registers, and atomic-update CSRs; silicon detection helpers (`is_ptp_dev_cn10ka`, `is_ptp_dev_cnf10ka`, `cn10k_ptp_errata`, `is_tstmp_atomic_update_supported`); global singleton `first_ptp_block`; atomic op enum values encoded into `PTP_CLOCK_CFG_ATOMIC_OP_MASK`.
- Core behavior: `ptp_start()` initializes clock source, external timestamping, seconds rollover, atomic mode, and compensation. `ptp_adjfine()` updates `PTP_CLOCK_COMP`, including CN10K errata-specific compensation via `ptp_calc_adjusted_comp()`. `ptp_atomic_update()` and `ptp_atomic_adjtime()` program atomic set/inc/dec paths. PPS support is managed by `ptp_pps_on()`, with `hrtimer`-based threshold repair on errata-affected CN10K parts.
- Dependencies/integration: uses Linux PCI, hrtimer, spinlocks, MMIO helpers, and mailbox-visible request/response structs from `mbox.h`; `rvu_probe()` acquires the singleton through `ptp_get()`, then later calls `ptp_start()` when firmware timing data is present.
- Risks: singleton discovery via `first_ptp_block` means AF depends on separate PTP PCI probe ordering; `ptp_get()` deliberately returns `-EPROBE_DEFER`/probe error states, so consumers must handle late binding. Timestamp reads mix seconds/nanoseconds under a spinlock, but many writes are unlocked and rely on hardware atomicity. Errata handling is highly silicon-specific; wrong revision/subsystem matching would silently corrupt time/PPS behavior.
- Study notes: track three timestamp formats separately: raw nanoseconds (`PTP_CLOCK_HI`), split sec+nsec (`read_ptp_tstmp_sec_nsec()`), and event timestamp register format in `ptp_get_tstmp()`. The mailbox op switch is the external contract surface.
