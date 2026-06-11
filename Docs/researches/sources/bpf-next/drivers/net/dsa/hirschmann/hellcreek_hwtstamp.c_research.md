# Research: sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek_hwtstamp.c

Source group: `group-002365-8f2f2bff162d`
Grouped report: `Docs/researches/groups/group-002365-8f2f2bff162d_research.md`

## `sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek_hwtstamp.c`
- Purpose: hardware timestamping support for Hellcreek, including ethtool timestamp capabilities, per-port hwtstamp config, RX/TX timestamp workflow, and integration with the PTP worker loop.
- Important symbols/config:
  `hellcreek_port_hwtstamp_set/get()`, `hellcreek_port_txtstamp()`, `hellcreek_port_rxtstamp()`, `hellcreek_hwtstamp_work()`, and `hellcreek_hwtstamp_setup()`.
  State bits `HELLCREEK_HWTSTAMP_ENABLED` and `HELLCREEK_HWTSTAMP_TX_IN_PROGRESS` gate runtime behavior.
- Dependencies: PTP header parsing/classification, local PTP register helpers, per-port queues in `struct hellcreek_port_hwtstamp`, and the PTP clock auxiliary worker.
- Integration role: bridges packet-path DSA hooks with the PTP block. TX timestamps are polled asynchronously; RX timestamps are carried inline via PTP header reserved fields and post-processed later.
- Risks:
  TX timestamping is single in-flight per port (`tx_skb` plus state bit); concurrent timestampable sends on one port are dropped at the software gate.
  RX handling reuses `skb->cb` through `SKB_PTP_TYPE`, so any conflicting consumer of `cb` on this path would be problematic.
  timeout/error handling frees the stored TX skb and logs, but there is no retry beyond worker rescheduling while within timeout.
- Study notes: the key model is “hardware embeds or exposes nanoseconds only; software reconstructs full time via PTP seconds tracking.” Follow `port_txtstamp/rxtstamp -> ptp_schedule_worker -> hellcreek_hwtstamp_work()`.
