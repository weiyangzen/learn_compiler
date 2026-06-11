# Research: sources/bpf-next/samples/pktgen/pktgen_sample05_flow_per_thread.sh

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/pktgen/pktgen_sample05_flow_per_thread.sh`
- Purpose / key symbols: creates exactly one fixed source-IP flow per pktgen thread; each `${DEV}@${thread}` gets `src_min=src_max=198.18.$((thread+1)).1`, shared destination, and optional `burst`.
- Dependencies / integration / risks / study notes: integrates as a scale/isolation test for receivers that should hash or silo flows per CPU; depends on thread numbering fitting the generated IPv4 scheme; study note is that burst defaults to `32`, so this sample combines “one flow per thread” with an aggressive transmit optimization unless disabled.
