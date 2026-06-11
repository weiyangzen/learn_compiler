# Research: sources/bpf-next/tools/virtio/ringtest/run-on-all.sh

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/virtio/ringtest/run-on-all.sh`
Convenience script that reruns a benchmark across CPU affinity combinations. It chooses the last online CPU as host affinity and iterates guest affinities, skipping host==guest unless `--sleep` is used; study note: argument parsing is simple shell text matching and can be brittle.
