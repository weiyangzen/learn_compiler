# Research: sources/bpf-next/virt/kvm/binary_stats.c

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/virt/kvm/binary_stats.c`
Shared implementation of the binary stats read ABI for VM/vCPU stats file descriptors. `kvm_stats_read()` lays out reads over header, fixed-size ID string, descriptors, and raw stats data according to offsets in `struct kvm_stats_header`. Study note: the file explicitly documents the ABI contract userspace is expected to follow.
