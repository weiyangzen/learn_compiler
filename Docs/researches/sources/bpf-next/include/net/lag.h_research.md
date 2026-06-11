# Research: sources/bpf-next/include/net/lag.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/lag.h`
Very small helper header for link aggregation, exposing `net_lag_port_dev_txable()` to abstract whether a team or bond slave is currently transmit-capable. It depends on team and bonding headers and integrates as a tiny compatibility shim for callers that do not want to branch on LAG implementation. Risk is minimal; the only study note is that transmit eligibility semantics come from team/bond subsystems, not this wrapper.
