# Research: sources/bpf-next/drivers/char/hw_random/ba431-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/ba431-rng.c`
- Purpose: Silex Insight BA431 TRNG driver with error-state detection and deferred reset recovery.
- Important symbols: BA431 state machine (`enum ba431_state`), `ba431_trng_reset()`, async `reset_work`, `atomic_t reset_pending`, FIFO-based `ba431_trng_read()`.
- Dependencies: platform MMIO, `readx_poll_timeout` using a helper predicate, workqueue API, DT compatible `"silex-insight,ba431-rng"`.
- Integration role: Feeds FIFO words to hwrng consumers and schedules background reset when the hardware enters an error state.
- Risks: `n *= sizeof(data)` is likely a bug because `sizeof(data)` is pointer size, not `sizeof(*data)`; read path may misreport byte counts on 32/64-bit differences; reset is best-effort and asynchronous.
- Study notes: Error handling deliberately tolerates transient empty FIFO, but any invalid state triggers a reset worker rather than synchronous recovery.
