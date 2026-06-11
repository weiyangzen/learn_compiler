# Research: sources/bpf-next/arch/mips/include/uapi/asm/sockios.h

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/sockios.h`
- Purpose: declares socket-level ioctl numbers for MIPS.
- Important symbols: `FIOGETOWN`, `FIOSETOWN`, `SIOCATMARK`, `SIOCSPGRP`, `SIOCGPGRP`, `SIOCGSTAMP_OLD`, `SIOCGSTAMPNS_OLD`.
- Dependencies/integration: built on `_IOR/_IOW` from `asm/ioctl.h`; consumed by networking and tty/socket ioctl paths.
- Risks/study notes: ioctl numbers are ABI-stable; only old timestamp ioctls are exposed here in the visible snippet.
