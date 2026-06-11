# Research: sources/bpf-next/tools/perf/util/kvm-stat-arch/book3s_hv_exits.h

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/kvm-stat-arch/book3s_hv_exits.h`
PowerPC HV exit/interruption vector mapping table, again as macro data for KVM stat decoding. It supplies human-readable names for exit codes seen in tracepoints. Integration is purely declarative. Risk is the same as above: drift from kernel meanings would mislabel reports.
