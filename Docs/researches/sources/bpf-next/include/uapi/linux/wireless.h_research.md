# Research: sources/bpf-next/include/uapi/linux/wireless.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/wireless.h`
Purpose: legacy Wireless Extensions userspace ABI. It defines a very large ioctl/event namespace, capability flags, parameter structs (`iw_param`, `iw_point`, `iw_freq`, `iw_quality`, etc.), WPA-related payloads, wireless statistics, `union iwreq_data`, `struct iwreq`, `iw_range`, private ioctl descriptors, and event layout macros. Dependencies include `types.h`, `socket.h`, `if.h`, and `stddef.h`; integration role is ioctl-based wireless control and event transport predating cfg80211/nl80211. Risks: extremely broad, pointer-bearing, 32/64-bit-sensitive ABI with many historical quirks preserved for compatibility.
