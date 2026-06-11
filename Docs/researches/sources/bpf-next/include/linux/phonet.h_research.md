# Research: sources/bpf-next/include/linux/phonet.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phonet.h`
- Purpose: kernel-side interface definitions for Phonet sockets/ioctl handling.
- Important symbols/config: `SIOCPNGAUTOCONF` ioctl number; `struct if_phonet_autoconf`; `struct if_phonet_req`; convenience alias `ifr_phonet_autoconf`.
- Dependencies/integration: builds on UAPI definitions from `uapi/linux/phonet.h`; intended to be shared by kernel networking code that services device ioctls for Phonet.
- Risks/study notes: fixed-size interface name buffer (`16`) mirrors legacy `ifreq` style layouts, so ABI layout stability matters more than extensibility.
