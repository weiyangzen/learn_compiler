# Research: sources/bpf-next/tools/testing/selftests/bpf/netcnt_common.h

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/netcnt_common.h`
Shared constants and value layouts for network-counting local storage tests. It defines upper-bound sizing assumptions for `bpf_local_storage_elem`, `BPF_LOCAL_STORAGE_MAX_VALUE_SIZE`, and two unions (`percpu_net_cnt`, `net_cnt`) sized to stress max-value/percpu allocation paths. Integration role is ABI/layout coordination between test BPF code and userspace. Risk is architectural sensitivity: the local-storage element size is estimated, not queried.
