# Research: sources/bpf-next/arch/s390/include/asm/fprobe.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/fprobe.h`
Purpose/role: tiny s390 override for generic fprobe behavior. It undefines and resets `FPROBE_HEADER_MSB_PATTERN` to `0`.

Integration/study note: this indicates the architecture’s instruction/header bit pattern expectations differ from the generic default.
