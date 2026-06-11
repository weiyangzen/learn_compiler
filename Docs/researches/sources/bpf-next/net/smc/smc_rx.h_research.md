# Research: sources/bpf-next/net/smc/smc_rx.h

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/smc/smc_rx.h`
- Purpose: receive-path API surface for SMC sockets.
- Important symbols: `smc_rx_init()`, `smc_rx_recvmsg()`, `smc_rx_wait()`, and inline `smc_rx_data_available()` which derives readable bytes from `conn->bytes_to_rcv`.
- Integration/risk/study notes: this header is thin, but the inline helper is part of wait/read predicates throughout `smc_rx.c`; negative results are possible after subtracting peeked bytes, so callers treat it as a signed readiness test.
