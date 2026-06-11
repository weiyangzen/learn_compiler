# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qede/qede_ptp.c

Source group: `group-002624-a707cbb9c36a`
Grouped report: `Docs/researches/groups/group-002624-a707cbb9c36a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qede/qede_ptp.c`
- Purpose: Precision Time Protocol support for `qede`, including PHC registration, clock adjustment/get/set operations, hardware timestamp filter configuration, and deferred Tx/Rx timestamp completion.
- Important symbols: private `struct qede_ptp` owns the QED PTP ops table, `ptp_clock_info`, `cyclecounter`, `timecounter`, a work item for deferred Tx timestamps, and serialized state such as `tx_skb`, filter settings, and a spinlock guarding both timecounters and QED PTP API calls.
- Clock operations: `qede_ptp_adjfine()`, `qede_ptp_adjtime()`, `qede_ptp_gettime()`, and `qede_ptp_settime()` form the PHC interface. Frequency adjustment goes through firmware/hardware via `ops->adjfreq()`, while time adjustment uses the kernel `timecounter`.
- Timestamp filter/configuration path: `qede_hwtstamp_set()` validates ioctl requests, stores requested `tx_type`/`rx_filter`, and calls `qede_ptp_cfg_filters()`, which translates Linux `HWTSTAMP_*` modes into QED-specific filter enums and toggles `QEDE_FLAGS_TX_TIMESTAMPING_EN`.
- Tx timestamp completion: `qede_ptp_tx_ts()` enforces a single outstanding timestamped Tx skb by using `QEDE_FLAGS_PTP_TX_IN_PRORGESS`; `qede_ptp_task()` polls `ops->read_tx_ts()`, converts cycles to ns with `timecounter_cyc2time()`, stamps the skb, or times out and frees it after `QEDE_PTP_TX_TIMEOUT`.
- Rx timestamp completion: `qede_ptp_rx_ts()` reads a hardware timestamp through `ops->read_rx_ts()` and writes it into `skb_hwtstamps()`. The caller-side gating for “timestamp recorded” versus “timesync packet” lives in the header inline helper.
- Lifecycle: `qede_ptp_enable()` allocates the context, enables PTP in hardware, initializes counters/work, configures initial filters, fills `ptp_clock_info`, and registers a PHC. `qede_ptp_disable()` unregisters the clock, cancels outstanding work, frees any held skb, disables hardware PTP, and clears `edev->ptp`.
- Risks and study notes: only one outstanding Tx timestamp is supported; skipped timestamps are counted in `edev->ptp_skip_txts`. The workqueue retry loop and flag clearing are easy sources of leaks or stale state if recovery/unload ordering changes.
