# Research: sources/bpf-next/include/rdma/rdma_counter.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/rdma_counter.h`
- Purpose: RDMA port/QP counter management API and in-kernel counter object definitions.
- Important symbols: `struct rdma_counter_mode`, `struct rdma_port_counter`, `struct rdma_counter`, and functions for init/release, auto-mode setup, bind/unbind, stat query, counter allocation-by-bind, mode query, and per-counter enable/disable.
- Dependencies: `linux/mutex.h`, `linux/pid_namespace.h`, `rdma/restrack.h`, `rdma/rdma_netlink.h`.
- Integration role: ties per-port counter policy and per-counter objects into the restrack/netlink control plane. `ib_verbs.h` exposes the corresponding driver hooks in `ib_device_ops`.
- Risks: concurrency matters because mode, binding, and stat ownership are mutable. Port-wide auto mode versus explicit counter binding can create policy interactions.
- Study notes: distinguish `rdma_port_counter` as per-port policy/state from `rdma_counter` as an allocated tracked object.
