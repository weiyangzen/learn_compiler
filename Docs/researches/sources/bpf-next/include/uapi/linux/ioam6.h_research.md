# Research: sources/bpf-next/include/uapi/linux/ioam6.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/ioam6.h`
- Purpose: IPv6 IOAM wire-format header definitions.
- Important symbols: unavailable/default ID constants; `struct ioam6_hdr`; `struct ioam6_trace_hdr` with endian-specific bitfields and `IOAM6_TRACE_DATA_SIZE_MAX`.
- Dependencies/integration: depends on byteorder and fixed-width types; paired with generic netlink and iptunnel IOAM headers below.
- Risks: packed bitfields are highly endian-sensitive; type bits inside the trace header are exposed both as `__be32` and per-bit struct fields. Any parser/generator must match exact wire format.
- Study notes: this is dataplane format, not configuration API.
