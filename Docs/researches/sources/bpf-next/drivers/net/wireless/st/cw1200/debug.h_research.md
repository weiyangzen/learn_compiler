# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/debug.h

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/debug.h`
- Declares `struct cw1200_debug_priv` and lightweight inline accounting helpers used across the driver.
- The counters focus on TX/RX totals, aggregation, multi-TX frames, cache misses, alignment fixes, TTL GC events, bursts, and block-ack stats.
- Integration role: a low-overhead instrumentation layer consumed by `debug.c` and updated by queue/BH/TX paths.
- Study note: helpers assume `priv->debug` is valid; they are intended to be used after `cw1200_debug_init()`.
