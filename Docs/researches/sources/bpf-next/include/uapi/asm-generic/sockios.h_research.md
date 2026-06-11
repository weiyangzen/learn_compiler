# Research: sources/bpf-next/include/uapi/asm-generic/sockios.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/asm-generic/sockios.h`
Purpose: generic socket ioctl number definitions.

- Important symbols/config: `FIOSETOWN`, `SIOCSPGRP`, `FIOGETOWN`, `SIOCGPGRP`, `SIOCATMARK`, `SIOCGSTAMP_OLD`, `SIOCGSTAMPNS_OLD`.
- Dependencies: none beyond include guard.
- Integration role: used by socket ioctl paths and by `asm-generic/socket.h` consumers needing ioctl numbers alongside sockopt numbers.
- Risks: only old timestamp ioctl values are present here; newer time64 handling lives elsewhere.
- Study notes: this is a minimal numeric ABI header, not a behavioral spec.
