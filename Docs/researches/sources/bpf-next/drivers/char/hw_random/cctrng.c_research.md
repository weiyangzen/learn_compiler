# Research: sources/bpf-next/drivers/char/hw_random/cctrng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/cctrng.c`
- Purpose: Arm CryptoCell TRNG driver with interrupt-driven entropy harvesting into a circular buffer plus runtime PM and FIPS error handling.
- Important symbols: `struct cctrng_drvdata`, circular buffer `data_buf/circ`, `pending_hw` atomic, `cctrng_read()` consumer path, `cc_trng_hw_trigger()`, `cc_trng_compwork_handler()` deferred ISR completion, ROSC sampling ratios from DT `arm,rosc-ratio`.
- Dependencies: CryptoCell register definitions from `cctrng.h`, IRQ/workqueue/PM/clk, FIPS hooks, DT compatibles for CryptoCell 703/713.
- Integration role: Acts as an asynchronous producer/consumer bridge between TRNG EHR interrupts and the synchronous hwrng core API.
- Risks: Concurrency is subtle across IRQ, workqueues, PM, and read-side lock; buffer refill is ignored when `spin_trylock` fails; driver intentionally panics on FIPS CRNGT error; “wait” argument is ignored in read.
- Study notes: Entropy is generated in EHR-sized chunks; driver rotates through multiple ring oscillators when autocorrelation/watchdog faults occur.
