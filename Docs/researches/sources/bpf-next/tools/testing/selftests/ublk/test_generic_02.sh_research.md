# Research: sources/bpf-next/tools/testing/selftests/ublk/test_generic_02.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_02.sh`
Purpose: checks that multiqueue null-target dispatch does not reorder sequential writes, using bpftrace to observe events. Important symbols: `trace/seq_io.bt`, `_get_disk_dev_t`, readiness polling for `BPFTRACE_READY`, and a pinned fio sequential write job. Integration role: cross-validates userspace/server ordering against kernel-visible behavior. Risk: heavily depends on the external BPF script and bpftrace startup timing.
