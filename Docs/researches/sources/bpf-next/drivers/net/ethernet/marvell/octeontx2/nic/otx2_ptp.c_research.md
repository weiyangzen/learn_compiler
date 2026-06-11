# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_ptp.c

Source group: `group-002541-5e177e8d914e`
Grouped report: `Docs/researches/groups/group-002541-5e177e8d914e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_ptp.c`
- Implements PTP clock registration and runtime behavior, with two modes: direct hardware time adjustment when AF reports atomic-update support, or a `cyclecounter`/`timecounter` shim otherwise.
- Important symbols: `otx2_ptp_init()`, `otx2_ptp_destroy()`, `otx2_ptp_enable()`, `otx2_ptp_hw_*` vs `otx2_ptp_tc_*`, `ptp_tstmp_read()`, `otx2_sync_tstamp()`, `otx2_ptp_extts_check()`.
- Dependencies: Linux PTP core, timecounter/cyclecounter APIs, mailbox PTP operations, and timestamp conversion helpers from `otx2_ptp.h`.
- Integration role: backs ethtool timestamp info and `ndo_hwtstamp_{get,set}` in the PF driver; also supports external timestamp and periodic output requests via the PHC interface.
- Risks: mailbox locking is inconsistent; some PTP mailbox ops take `mbox.lock`, others do not, so serialization depends on caller context. `otx2_ptp_destroy()` cancels `synctstamp_work` but not `extts_work`, leaving a visible use-after-free risk if external timestamping had been enabled.
- Study notes: `is_tstmp_atomic_update_supported()` is the capability fork. Non-atomic mode uses `timecounter_cyc2time`; atomic mode treats hardware timestamps as already-correct nanoseconds.
