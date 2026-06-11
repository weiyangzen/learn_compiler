# Research: sources/bpf-next/include/linux/sonet.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/sonet.h`
Small kernel/private SONET support header pairing the UAPI SONET stats layout with kernel `atomic_t` storage. `struct k_sonet_stats` is generated from `__SONET_ITEMS`, and the exported helpers copy or subtract kernel atomic counters into user-facing `struct sonet_stats`. Integration is straightforward: drivers accumulate in `k_sonet_stats`, then convert when servicing ioctl or reporting paths. Risk is mostly macro-coupling: this header depends on `__SONET_ITEMS` from the UAPI side to keep kernel and userspace layouts aligned.
