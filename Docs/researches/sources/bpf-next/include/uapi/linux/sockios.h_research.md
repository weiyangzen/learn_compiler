# Research: sources/bpf-next/include/uapi/linux/sockios.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/sockios.h`
Purpose: exports Linux socket `ioctl()` numbers and aliases for routing, interface management, ARP/RARP, bonding, bridge, timestamping, and protocol/device-private ranges. Key points: `SIOCGSTAMP*_NEW`/`SIOCGSTAMPNS*_NEW` plus compat-selecting `SIOCGSTAMP` macros depend on `<asm/bitsperlong.h>` and `<asm/sockios.h>`; integration is direct userspace/kernel ABI for networking tools. Risks/study: timestamp ioctl selection is libc-layout and word-size sensitive, many values are legacy/deprecated aliases, and numeric stability is ABI-critical.
