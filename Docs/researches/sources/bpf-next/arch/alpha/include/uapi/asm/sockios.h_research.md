# Research: sources/bpf-next/arch/alpha/include/uapi/asm/sockios.h

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/sockios.h`
- Purpose: declares socket ioctl numbers like `FIOGETOWN`, `SIOCGPGRP`, and old timestamp ioctls.
- Dependencies/integration/risk/study notes: relies on `_IOR/_IOW` and `pid_t` being available from include context rather than local includes. That loose dependency pattern is the main study point and risk: header ordering matters.
