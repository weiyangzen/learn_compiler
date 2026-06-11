# Research: sources/bpf-next/samples/pktgen/pktgen_sample02_multiqueue.sh

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/pktgen/pktgen_sample02_multiqueue.sh`
- Purpose / key symbols: multiqueue pktgen setup across a thread range `$F_THREAD..$L_THREAD`; derives per-thread device aliases as `${DEV}@${thread}`, enables `QUEUE_MAP_CPU`, and applies shared destination plus randomized UDP source-port configuration.
- Dependencies / integration / risks / study notes: depends on shared helper scripts for thread bounds, parameter parsing, and pktgen command emission; integrates with NIC queue/CPU affinity expectations by mirroring thread IDs into queue mapping; study note is that this sample assumes thread numbers are the desired CPU mapping and leaves IRQ affinity as an external tuning step.
