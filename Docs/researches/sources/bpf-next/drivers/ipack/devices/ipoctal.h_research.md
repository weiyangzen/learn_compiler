# Research: sources/bpf-next/drivers/ipack/devices/ipoctal.h

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/ipack/devices/ipoctal.h`
- Purpose: small shared header for IP-OCTAL channel counts and statistics.
- Important symbols: `NR_CHANNELS`, `IPOCTAL_MAX_BOARDS`, `MAX_DEVICES`, `struct ipoctal_stats`.
- Dependencies/integration: used by `ipoctal.c` for bookkeeping and sizing.
- Study notes: stats structure is software-only state; hardware register layout lives separately in `scc2698.h`.
