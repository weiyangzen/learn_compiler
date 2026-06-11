# Research: sources/bpf-next/include/uapi/linux/isst_if.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/isst_if.h`
Purpose: ioctl ABI for Intel Speed Select / SST control from userspace. Important symbols: platform info, CPU mapping, PUNIT register/mailbox/MSR command structs, CLOS/core-power/perf-level data structs, many flexible-array command wrappers, and `ISST_IF_*` ioctl numbers. Dependencies/integration: only `<linux/types.h>` plus ioctl macros implied by userspace inclusion context; ties system software to firmware/driver capabilities and per-socket/power-domain controls. Risks/study notes: many ioctls are batch-oriented and use one-element trailing arrays, so allocation sizing and returned count semantics matter; fields mix logical CPU, PUNIT CPU, socket and domain IDs.
