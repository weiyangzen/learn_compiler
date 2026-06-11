# Research: sources/bpf-next/net/smc/smc_tx.h

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/smc/smc_tx.h`
- Purpose: transmit-path API and one inline helper.
- Important symbols: `smc_tx_prepared_sends()` computes prepared-but-unsent bytes from cursors; the header also exports wakeup, workqueue, sendmsg, consumer-update, and ISM-write entry points.
- Integration/risk/study notes: the inline helper is central to “is there queued send work?” checks, so cursor integrity in the core structures directly affects flow control.
