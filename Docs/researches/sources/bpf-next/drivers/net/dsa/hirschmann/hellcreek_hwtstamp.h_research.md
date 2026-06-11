# Research: sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek_hwtstamp.h

Source group: `group-002365-8f2f2bff162d`
Grouped report: `Docs/researches/groups/group-002365-8f2f2bff162d_research.md`

## `sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek_hwtstamp.h`
- Purpose: declarations and timestamp-register definitions for Hellcreek hardware timestamping.
- Important symbols/config:
  RX/TX timestamp register offsets (`PR_TS_*`), status bits `PR_TS_STATUS_TS_AVAIL` / `PR_TS_STATUS_TS_LOST`, `SKB_PTP_TYPE`, and `TX_TSTAMP_TIMEOUT`.
- Dependencies: shared by `hellcreek_hwtstamp.c` and `hellcreek_ptp.c`, and depends on `hellcreek.h`.
- Integration role: small interface layer exposing timestamping entry points to the main driver and constants to the implementation.
- Risks:
  `SKB_PTP_TYPE` stores an `unsigned int` directly in `skb->cb`; that is common in drivers but implicitly claims `cb` ownership for this path.
  timeout comment says software “enounter” delays; minor typo only.
- Study notes: this header is short but clarifies the per-port register mapping: only user ports 2 and 3 have explicit timestamp register definitions in this visible subset.
