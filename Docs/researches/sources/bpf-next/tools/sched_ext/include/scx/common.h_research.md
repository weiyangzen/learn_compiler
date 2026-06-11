# Research: sources/bpf-next/tools/sched_ext/include/scx/common.h

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/include/scx/common.h`
The userspace counterpart to `common.bpf.h`, providing base typedefs, fatal error macros (`SCX_BUG`, `SCX_BUG_ON`), `RESIZE_ARRAY()` for libbpf map resizing/remapping, and inclusion of compat, enums, exit-info, and arena-user headers. It integrates directly with generated skeletons and libbpf maps to prepare variable-length data sections before load. Important dependency is libbpf’s map-resize and initial-value APIs. Risk/study note: `RESIZE_ARRAY()` assumes the target array is the trailing object in a resizable data section, matching the BPF-side contract.
