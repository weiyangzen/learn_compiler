# Research: sources/bpf-next/samples/pktgen/pktgen_bench_xmit_mode_queue_xmit.sh

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/pktgen/pktgen_bench_xmit_mode_queue_xmit.sh`
- Purpose: pktgen benchmark script for measuring the egress qdisc path via `xmit_mode queue_xmit`.
- Key symbols: nearly the same setup flow as the RX-path script, but forbids `BURST` and sets `xmit_mode queue_xmit` for each configured device instance.
- Dependencies/integration: same shared shell helpers and pktgen procfs ABI.
- Risks/study notes: the no-burst check is important because queue_xmit mode does not support it; otherwise this is the clearest comparison point against the `netif_receive` benchmark.
