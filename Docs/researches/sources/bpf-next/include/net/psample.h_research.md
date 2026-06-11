# Research: sources/bpf-next/include/net/psample.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/psample.h`
- Purpose: API for packet sampling groups and sample metadata delivery to psample consumers.
- Important symbols: `struct psample_group`, `struct psample_metadata`, group get/take/put, and `psample_sample_packet`.
- Dependencies: psample UAPI, list, net namespace, optional `CONFIG_PSAMPLE`.
- Integration role: lets switch/TC/driver code export sampled packets plus metadata such as truncation, ingress/egress ifindex, queue occupancy, latency, and user cookies.
- Risks/study notes: sampling call compiles to a no-op without `CONFIG_PSAMPLE`; metadata has validity bitfields, so producers must set the corresponding flags consistently.
