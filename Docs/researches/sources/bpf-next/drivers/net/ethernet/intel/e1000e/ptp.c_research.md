# Research: sources/bpf-next/drivers/net/ethernet/intel/e1000e/ptp.c

Source group: `group-002483-4dcf9f3d49f1`
Grouped report: `Docs/researches/groups/group-002483-4dcf9f3d49f1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/ptp.c`
- Purpose: Precision Time Protocol support for `e1000e`, implementing the PHC callbacks, timecounter management, optional ART cross-timestamping, and periodic overflow maintenance.
- Important symbols: PHC ops `e1000e_phc_adjfine`, `e1000e_phc_adjtime`, `e1000e_phc_gettimex`, `e1000e_phc_settime`, `e1000e_phc_enable`; optional `e1000e_phc_get_syncdevicetime`/`e1000e_phc_getcrosststamp`; lifecycle hooks `e1000e_ptp_init` and `e1000e_ptp_remove`.
- Dependencies: Linux PTP/timekeeping APIs (`ptp_clock_info`, `timecounter`, `cyclecounter`, `get_device_system_crosststamp`), hardware timestamp registers (`TIMINCA`, `SYSSTMPL/H`, `PLTSTMPL/H`, `TSYNCTXCTL`, `TSYNCRXCTL`), and adapter serialization via `adapter->systim_lock`.
- Integration role: bridges NIC timestamp hardware into the kernel PHC subsystem; `e1000e_ptp_init` publishes the clock only for adapters marked with `FLAG_HAS_HW_TIMESTAMP` and tunes `max_adj` by MAC generation and clock source mode.
- Risks: comments explicitly note non-monotonic raw `SYSTIM` reads; correctness depends on wrapping all timecounter touches with `systim_lock`. Cross-timestamp support is conditional on both hardware generation and `X86_FEATURE_ART`.
- Another risk: the sync-device-time path polls `TSYNCTXCTL_SYNC_COMP` only a few times (`MAX_HW_WAIT_COUNT == 3`), so failures surface quickly as `-ETIMEDOUT`.
- Study notes: the core model is “hardware cycle counter + kernel timecounter translation”; focus on how `TIMINCA` frequency adjustment and `timecounter_*` helpers separate raw hardware units from nanosecond time.
