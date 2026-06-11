# Research: sources/bpf-next/arch/s390/kernel/topology.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/topology.c`
- Manages CPU topology discovery, masks, polarization/dispatching mode, and scheduler-domain rebuild triggers for s390 hardware topology.
- Internal linked lists of `mask_info` represent drawers/books/sockets; `cpu_topology[]` stores per-CPU IDs and masks used by generic scheduler topology hooks.
- `tl_to_masks()` parses STSI level 15 topology entries into mask lists; `update_cpu_masks()` derives thread/core/book/drawer/package masks and hiperdispatch state from `cpu_setup_mask`, SMT settings, and topology mode.
- Topology mode can be hardware, single, or package emulation; early param `topology=` and sysctl `/proc/sys/s390/topology` switch behavior. `dispatching` sysfs and `polarization` sysctl drive PTF horizontal/vertical dispatch management.
- Integration role: called from SMP bringup/hotplug and topology rescan paths; also updates `CIF_DEDICATED_CPU` flags on all CPUs.
- Risks/study notes: many updates depend on `smp_cpu_state_mutex` plus scheduler rebuild timing; STSI parsing must match firmware layout; topology polling timer is heuristic and intentionally racy.
