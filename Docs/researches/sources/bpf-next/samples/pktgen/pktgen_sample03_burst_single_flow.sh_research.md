# Research: sources/bpf-next/samples/pktgen/pktgen_sample03_burst_single_flow.sh

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/pktgen/pktgen_sample03_burst_single_flow.sh`
- Purpose / key symbols: tuned “single flow” throughput sample emphasizing pktgen `burst`; defaults `BURST=32`, `COUNT=0`, `CLONE_SKB=0`, configures one queue-mapped device per thread, and deliberately avoids any source randomization to keep traffic as a single UDP flow.
- Dependencies / integration / risks / study notes: integrates with pktgen’s `burst` support to reduce transmit-doorbell overhead; optional `DST_PORT` still uses `UDPDST_RND`, so “single flow” only stays single-flow if no destination-port range is supplied; useful study point is the contrast with sample01/02, where randomness is used to spread load instead of stressing one receiver path.
