# Research: sources/bpf-next/include/trace/events/kyber.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/kyber.h`
- Purpose: traces kyber I/O scheduler latency measurements, queue-depth adjustments, and throttling decisions.
- Important symbols: `kyber_latency`, `kyber_adjust`, and `kyber_throttled`; domain/type strings are copied into fixed-size arrays.
- Dependencies/integration: tied to block-layer scheduling on `dev_t`. Risk/study note: truncation is possible if producer strings exceed `DOMAIN_LEN`/`LATENCY_TYPE_LEN`, so traces assume short canonical labels.
