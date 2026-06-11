# Research: sources/bpf-next/include/uapi/linux/ioam6_iptunnel.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/ioam6_iptunnel.h`
- Purpose: lightweight tunnel attribute namespace for injecting IPv6 IOAM.
- Important symbols: mode enum `IOAM6_IPTUNNEL_MODE_*`; attr enum `IOAM6_IPTUNNEL_*`; insertion frequency bounds `IOAM6_IPTUNNEL_FREQ_MIN/MAX`.
- Dependencies/integration: uses `struct in6_addr` and `struct ioam6_trace_hdr` indirectly by documented payload type; likely nested in route/lwtunnel netlink config.
- Risks: frequency is expressed as “k over n” with wide numeric range, so validation matters. `DST`/`SRC` are only meaningful for certain modes.
- Study notes: this is a small policy/config header sitting above the on-wire IOAM trace format.
