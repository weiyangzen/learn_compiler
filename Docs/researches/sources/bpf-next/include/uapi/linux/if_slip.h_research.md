# Research: sources/bpf-next/include/uapi/linux/if_slip.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/if_slip.h`
- Purpose: SLIP/CSLIP/KISS mode flags and private ioctls.
- Important symbols: `SL_MODE_*`, `SL_OPT_*`, `SIOCSKEEPALIVE`, `SIOCGKEEPALIVE`, `SIOCSOUTFILL`, `SIOCGOUTFILL`, `SIOCSLEASE`, `SIOCGLEASE`.
- Dependencies/integration: relies on `SIOCDEVPRIVATE` coming from broader socket ioctl headers.
- Risks: legacy private ioctl numbering; semantics are driver-specific and not self-describing.
- Study notes: mostly historical serial-line networking control.
