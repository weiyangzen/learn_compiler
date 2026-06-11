# Research: sources/bpf-next/include/uapi/linux/ioprio.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/ioprio.h`
Purpose: encodes Linux I/O priority class, level, and optional hint bits for `ioprio_get/set` and schedulers. Important symbols: bit layout macros `IOPRIO_CLASS_SHIFT`, `IOPRIO_PRIO_CLASS`, `IOPRIO_PRIO_DATA`, classes `IOPRIO_CLASS_RT/BE/IDLE`, hint space `IOPRIO_HINT_*`, and inline constructor `ioprio_value()`. Dependencies/integration: depends only on `<linux/stddef.h>` and `<linux/types.h>`; user space and kernel schedulers must agree on the 16-bit packing format. Risks/study notes: invalid inputs collapse to `IOPRIO_CLASS_INVALID << IOPRIO_CLASS_SHIFT`, so callers that hand-roll packing can silently create unusable values; hints are advisory and kernel/device dependent.
