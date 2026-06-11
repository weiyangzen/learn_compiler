# Research: sources/bpf-next/include/uapi/linux/kernel.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/kernel.h`
Purpose: very small umbrella UAPI header exposing general kernel-adjacent definitions. Important symbols: only included headers `<linux/sysinfo.h>` and `<linux/const.h>`. Dependencies/integration: acts as a compatibility include point for userspace expecting `linux/kernel.h`. Risks/study notes: no direct ABI definitions here; actual study should follow included headers if they are relevant.
